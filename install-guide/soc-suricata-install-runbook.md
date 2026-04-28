# SOC VM2 — Suricata NIDS: Complete Install Runbook

> Written after a real install session. Every command here was tested live.
> Follow the order exactly.

---

## What Is Suricata?

Suricata is an open-source **Network Intrusion Detection System (NIDS)**.
It sits passively on the network, watches all passing traffic in real time,
and compares it against a ruleset to detect attacks, port scans, malware
communication, and suspicious patterns.

**How it works — no agents:**
Suricata does NOT install agents on other machines. It listens on a network
interface in promiscuous mode — like a wire tap — and analyzes every packet.
This is fundamentally different from Wazuh, which requires an agent per host.

**Modes:**
| Mode | Description |
|---|---|
| IDS (passive) | Detects and logs — does not block anything → used in this lab |
| IPS (inline) | Can actively drop/block traffic → requires special network bridge setup |

**Pros:**
- Multi-threaded engine — handles gigabit traffic easily
- Protocol-aware parsing (HTTP, DNS, TLS, SMB, SSH, etc.)
- Outputs structured EVE JSON → feeds directly into Wazuh/SIEM
- Free, massive Emerging Threats community ruleset
- Supports Lua scripting for custom detections

**Cons:**
- No GUI — pure backend engine, logs only
- Default ruleset produces false positives — requires tuning
- Must be positioned where it can actually see traffic (bridge/mirror)
- Does not correlate events on its own — Wazuh handles that

---

## VM Specification

| Property | Value |
|---|---|
| VM Name | `soc-suricata` |
| Role | NIDS — network traffic inspection and alerting |
| OS | Ubuntu Server 22.04 LTS |
| CPU | 2 cores |
| RAM | 3–4 GB |
| Storage | 20–30 GB |
| IP Address | `192.168.10.92/24` (static) |
| Hostname | `soc-suricata` |
| Capture Interface | `enp6s18` (same as management in this lab setup) |

---

## Network Architecture Note

> **Lab-specific decision — read before touching the config.**

In this homelab, all SOC VMs run on a **Proxmox server** connected to a
**Netgear GS308E** managed switch. The GS308E v4 firmware does **not support
port mirroring** despite being a managed switch.

**Solution used:** Suricata listens on `enp6s18` — the same interface used
for management traffic on `vmbr0`. This means Suricata sees:
- All traffic between SOC VMs on Proxmox
- All traffic from SOC VMs to/from the network

Suricata misses: direct traffic between physical hosts (irrelevant for now).

**Future plan:** When the PA-220 firewall is wired in and `vmbr1` is active,
Suricata will be moved to a dedicated capture interface on an isolated lab
segment (`192.168.20.0/24`).

The Proxmox host has a second NIC (`enxa0cec8fb1ed7` via USB-C) and `vmbr1`
already configured — reserved for this future phase.

---

## Before You Begin — Checklist

```bash
# 1. Verify static IP
ip a

# 2. Verify hostname
hostname

# 3. Check RAM
free -h

# 4. Check internet access
ping -c 3 8.8.8.8

# 5. Confirm interface name (note it — you will need it in config)
ip a show enp6s18
```

Expected interface output:
```
2: enp6s18: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet 192.168.10.92/24 ...
```

---

## Step 1 — Update the System

```bash
sudo apt update && sudo apt upgrade -y
```

---

## Step 2 — Add Suricata Repository and Install

```bash
sudo add-apt-repository ppa:oisf/suricata-stable -y
sudo apt update
sudo apt install suricata -y
```

What gets installed alongside Suricata:
- `libhyperscan5` — fast multi-pattern matching engine
- `libluajit` — Lua scripting support for custom rules
- `libevent` — async I/O library
- `libnetfilter-queue1` — needed for IPS mode (not used in IDS mode)

After install, Suricata **will fail to start automatically** — this is expected.
It tries to bind to `eth0` which does not exist on this VM.

---

## Step 3 — Verify Installation

```bash
suricata -V
sudo systemctl status suricata
```

Expected: version `8.0.4`, service `failed` — normal at this stage.

Check the actual error to confirm it's only the interface issue:

```bash
sudo journalctl -u suricata --no-pager | tail -20
```

Expected error lines:
```
E: af-packet: eth0: failed to find interface type: No such device
E: af-packet: eth0: failed to init socket for interface
```

Good — exactly what we expect. Proceed to config.

---

## Step 4 — Edit suricata.yaml

```bash
sudo nano /etc/suricata/suricata.yaml
```

### Change 1 — HOME_NET (around line 15)

Find:
```yaml
HOME_NET: "[192.168.0.0/16,10.0.0.0/8,172.16.0.0/12]"
```

Change to:
```yaml
HOME_NET: "[192.168.10.0/24]"
```

> This tells Suricata which IPs are "yours". Rules use this to decide
> direction — attack coming IN to HOME_NET vs going OUT.

---

### Change 2 — Capture Interface

Use `Ctrl+W` in nano to search for: `af-packet`

Find:
```yaml
af-packet:
  - interface: eth0
```

Change to:
```yaml
af-packet:
  - interface: enp6s18
```

> Must match exactly what `ip a` shows. Wrong name = Suricata starts but
> sees and logs nothing.

---

### Change 3 — Verify EVE JSON Output

Use `Ctrl+W` to search for: `eve-log`

Confirm this block exists and `enabled: yes`:
```yaml
- eve-log:
    enabled: yes
    filetype: regular
    filename: eve.json
```

> EVE JSON is the structured log format that Wazuh reads.
> If this is disabled, the SIEM integration won't work.

Save: `Ctrl+X` → `Y` → `Enter`

---

## Step 5 — Test the Configuration

Always test before starting — catches syntax errors and wrong interface names:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

Expected output (all of these must appear):
```
Info: logopenfile: fast output device (regular) initialized: fast.log
Info: logopenfile: eve-log output device (regular) initialized: eve.json
Info: logopenfile: stats output device (regular) initialized: stats.log
Warning: detect: No rule files match the pattern /var/lib/suricata/rules/suricata.rules
```

The warning about rules is expected — we haven't downloaded them yet.
**If you see any ERROR lines — stop and fix before proceeding.**

---

## Step 6 — Download Rules (Emerging Threats)

```bash
sudo suricata-update
```

This downloads the **Emerging Threats Open** ruleset — the industry standard
free ruleset covering thousands of known attack patterns.

Expected final lines:
```
INFO - Loaded x rules
INFO - Saving rules to /var/lib/suricata/rules/suricata.rules
INFO - Writing rules distribution map
```

> Run this regularly to keep rules current (weekly or via cron job later).

---

## Step 7 — Start and Enable Suricata

```bash
sudo systemctl start suricata
sudo systemctl enable suricata
sudo systemctl status suricata
```

Expected: `active (running)`

---

## Step 8 — Verify Traffic is Being Logged

```bash
sudo tail -f /var/log/suricata/eve.json
```

You should see JSON lines appearing as network traffic flows through the interface.
Hit `Ctrl+C` to stop.

Also check the fast log for any immediate alerts:
```bash
sudo tail -f /var/log/suricata/fast.log
```

---

## Log File Reference

| File | Purpose |
|---|---|
| `/var/log/suricata/eve.json` | Main structured log — fed into Wazuh |
| `/var/log/suricata/fast.log` | Human-readable alert log |
| `/var/log/suricata/stats.log` | Engine performance stats |
| `/var/log/suricata/suricata.log` | Engine startup/error log |

---

## Correct Install Order — Summary

```
1.  apt update && apt upgrade
2.  add-apt-repository ppa:oisf/suricata-stable
3.  apt install suricata
4.  (service fails — expected, eth0 missing)
5.  journalctl → confirm it's only the interface error
6.  nano /etc/suricata/suricata.yaml:
      - HOME_NET → 192.168.10.0/24
      - af-packet interface → enp6s18
      - eve-log → enabled: yes (confirm)
7.  suricata -T → config test must pass (no ERRORs)
8.  suricata-update → download Emerging Threats rules
9.  systemctl start suricata
10. systemctl status suricata → active (running)
11. tail -f /var/log/suricata/eve.json → verify logging
```

---

## Troubleshooting Reference

| Problem | Cause | Fix |
|---|---|---|
| `eth0: No such device` | Default config not updated | Edit `suricata.yaml` → set correct interface |
| Service starts but eve.json empty | Wrong interface name or promiscuous issue | Double-check `ip a`, confirm interface name in yaml |
| `No rule files match` warning | Rules not downloaded yet | Run `sudo suricata-update` |
| Config test shows ERRORs | YAML syntax error | Check indentation — YAML is whitespace-sensitive |
| Service crashes after rules loaded | Not enough RAM | Check `free -h`, Suricata needs at least 2–3 GB |
| `fast.log` full of false positives | Ruleset not tuned | Tune `HOME_NET` correctly, suppress known-good traffic |

---

## What Comes Next

1. Install Wazuh Agent on this VM → forwards `eve.json` to Wazuh Manager
2. Configure Wazuh to ingest Suricata EVE JSON (built-in decoder exists)
3. Verify Suricata alerts appear in Wazuh Dashboard
4. Test: run an SSH brute force against `lab-target` → alert should appear in both
   `fast.log` and Wazuh Dashboard

**Integration pipeline:**
```
Attack traffic
    → enp6s18 (Suricata capture)
    → /var/log/suricata/eve.json
    → Wazuh Agent
    → Wazuh Manager (192.168.10.91)
    → Alert in Dashboard
```
