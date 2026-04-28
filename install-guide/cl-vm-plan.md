# SOC VM1 — Wazuh SIEM: Complete Install Runbook

> Written after a real install session. Every command here was tested live.
> Follow the order exactly — skipping steps or wrong order will break the install.

---

## What Is Wazuh?

Wazuh is an open-source SIEM (Security Information and Event Management) platform.
It collects logs from monitored hosts via lightweight agents, normalizes and correlates
events on a central Manager, stores everything in an OpenSearch database (Indexer),
and presents it all in a web Dashboard.

**Architecture — three components, one machine (single-node):**

| Component | What it does |
|---|---|
| Wazuh Indexer | OpenSearch database — stores all events, logs, alerts |
| Wazuh Manager | The brain — receives agent data, runs detection rules, generates alerts |
| Wazuh Dashboard | Web UI — your main interface for investigating events |
| Filebeat | Ships Manager output into the Indexer reliably (installed alongside Manager) |

**Pros:** Free, powerful, active community, built-in ruleset for common attacks,
integrates well with Suricata and Zeek, GDPR/PCI compliance modules included.

**Cons:** Resource-heavy (OpenSearch alone uses 2–3 GB RAM), dashboard can be slow
on minimal hardware, configuration complexity increases with scale.

---

## VM Specification

| Property | Value |
|---|---|
| VM Name | `soc-wazuh` |
| Role | SIEM — central log collection, correlation, alerting |
| OS | Ubuntu Server 22.04 LTS |
| CPU | 4 cores |
| RAM | 8 GB (absolute minimum — do not go lower) |
| Storage | 50–80 GB |
| IP Address | `192.168.10.91/24` (static) |
| Hostname | `soc-wazuh` |

---

## Before You Begin — Checklist

Run these checks before touching the Wazuh installer:

```bash
# 1. Verify static IP is assigned and correct
ip a

# 2. Verify hostname
hostname

# 3. Check available RAM — must show ~8GB total
free -h

# 4. Confirm internet access (for downloading packages)
ping -c 3 8.8.8.8

# 5. Check no conflicting services on critical ports
sudo ss -tlnp | grep -E '443|9200|1514|1515|55000'
# Expected: no output (all ports free)
```

---

## Step 1 — System Preparation

```bash
# Update all packages
sudo apt update && sudo apt upgrade -y

# Set hostname
sudo hostnamectl set-hostname soc-wazuh

# CRITICAL: Set kernel parameter required by OpenSearch
# Without this, wazuh-indexer will fail to start
sudo sysctl -w vm.max_map_count=262144

# Make it permanent across reboots
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

---

## Step 2 — Download Install Script and Config

```bash
cd ~

# Download the Wazuh assistant script
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh

# Download the config template
curl -sO https://packages.wazuh.com/4.7/config.yml
```

---

## Step 3 — Edit the Config File

```bash
sudo nano config.yml
```

Replace the entire content with the following.
**Use your actual server IP — do not leave the placeholder.**

```yaml
nodes:
  indexer:
    - name: node-1
      ip: "192.168.10.91"

  server:
    - name: wazuh-1
      ip: "192.168.10.91"

  dashboard:
    - name: dashboard
      ip: "192.168.10.91"
```

Save and exit: `Ctrl+X` → `Y` → `Enter`

---

## Step 4 — Generate SSL Certificates

```bash
sudo chmod +x wazuh-install.sh

sudo bash wazuh-install.sh --generate-config-files
```

This creates `wazuh-install-files.tar` in your home directory.
**Do not delete this file.** It contains all generated certificates and passwords.

---

## Step 5 — Install Wazuh Indexer

```bash
sudo bash wazuh-install.sh --wazuh-indexer node-1
```

When finished, start and enable the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-indexer
sudo systemctl start wazuh-indexer

# Verify it is running
sudo systemctl status wazuh-indexer
```

Expected: `active (running)`, memory usage around 2–2.5 GB.

### ⚠️ Important — "Security not initialized" is NORMAL here

```bash
curl -k https://192.168.10.91:9200
# Returns: OpenSearch Security not initialized.
```

This is expected at this stage. Security gets initialized in Step 7.
**Do not try to fix it now — just proceed.**

---

## Step 6 — Install Wazuh Manager + Filebeat

```bash
sudo bash wazuh-install.sh --wazuh-server wazuh-1
```

> If you see `ERROR: components already installed`, add `--overwrite`:
> ```bash
> sudo bash wazuh-install.sh --wazuh-server wazuh-1 --overwrite
> ```

When finished, verify both services:

```bash
sudo systemctl status wazuh-manager filebeat
```

Expected: both `active (running)`.
Wazuh Manager will show ~10–12 child processes (analysisd, remoted, authd, etc.) — this is normal.

---

## Step 7 — Initialize the Indexer Cluster Security

> **This step is critical and easy to miss.**
> The Dashboard install will fail without it.
> The install script does NOT do this automatically.

```bash
sudo bash wazuh-install.sh --start-cluster
```

Expected output:
```
INFO: Wazuh indexer cluster security configuration initialized.
INFO: Wazuh indexer cluster started.
```

### Verify the Indexer is now fully operational

First, get your admin password:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

The file contains all generated passwords. The one you need is:
```
indexer_username: 'admin'
indexer_password: '<your generated password>'
```

Test the indexer with credentials (use single quotes around the password):

```bash
curl -k -u admin:'YOUR_ADMIN_PASSWORD' https://192.168.10.91:9200
```

Expected: a JSON response showing cluster name `wazuh-indexer-cluster` and node name `node-1`.
If you still see `Security not initialized` — re-run `--start-cluster` and wait 30 seconds before testing again.

---

## Step 8 — Install Wazuh Dashboard

Only run this after Step 7 is confirmed working.

```bash
sudo bash wazuh-install.sh --wazuh-dashboard dashboard
```

Expected final output:
```
INFO: Wazuh dashboard web application initialized.
INFO: --- Summary ---
INFO: You can access the web interface https://192.168.10.91:443
    User: admin
    Password: <your password>
INFO: Installation finished.
```

---

## Step 9 — Open Firewall Ports

```bash
sudo ufw allow 443/tcp      # Dashboard (HTTPS)
sudo ufw allow 1514/tcp     # Agent communication
sudo ufw allow 1515/tcp     # Agent registration
sudo ufw allow 9200/tcp     # Indexer API (internal use)
sudo ufw allow 55000/tcp    # Manager REST API

sudo ufw reload
sudo ufw status
```

---

## Step 10 — Final Verification

```bash
# All four services must be active
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard filebeat

# Confirm all ports are listening
sudo ss -tlnp | grep -E '443|1514|1515|9200|55000'
```

---

## Step 11 — Access the Dashboard

Open a browser and navigate to:

```
https://192.168.10.91
```

- Browser will show a certificate warning — click **Advanced → Accept / Proceed**
- Login with: `admin` and the password from your `wazuh-passwords.txt`
- You will land on the Wazuh overview with **0 agents connected** — this is correct

**Wazuh is fully installed.**

---

## Passwords File — Reference

Location: extracted from `~/wazuh-install-files.tar`

| Username | Purpose |
|---|---|
| `admin` | Main dashboard login + Indexer API |
| `kibanaserver` | Internal Dashboard ↔ Indexer connection |
| `logstash` | Filebeat → Indexer writes |
| `readall` | Read-only access to all indices |
| `wazuh` | Wazuh Manager REST API |
| `wazuh-wui` | Dashboard ↔ Manager API connection |

---

## Correct Install Order — Summary

```
1. Prepare system (update, hostname, vm.max_map_count)
2. Download wazuh-install.sh + config.yml
3. Edit config.yml with correct IP
4. --generate-config-files      → creates certs + wazuh-install-files.tar
5. --wazuh-indexer node-1       → installs OpenSearch
6. --wazuh-server wazuh-1       → installs Manager + Filebeat
7. --start-cluster              → initializes OpenSearch security (DO NOT SKIP)
8. Verify indexer with curl     → must return JSON cluster info
9. --wazuh-dashboard dashboard  → installs Dashboard
10. Open firewall ports
11. Open browser → https://192.168.10.91
```

---

## Troubleshooting Reference

| Problem | Cause | Fix |
|---|---|---|
| Indexer fails to start | `vm.max_map_count` too low or not enough RAM | Check `sysctl vm.max_map_count` (must be `262144`), check RAM with `free -h` |
| `OpenSearch Security not initialized` during curl | `--start-cluster` not run yet | Run `--start-cluster`, wait 30s, retry |
| Dashboard install fails with "security settings not initialized" | `--start-cluster` was skipped | Run `--start-cluster`, verify curl returns JSON, then redo dashboard install |
| `components already installed` error | Partial previous install exists | Add `--overwrite` flag to the command |
| Dashboard loads but login fails | Wrong password | Re-extract from `wazuh-passwords.txt` using `tar` command above |
| Port 443 unreachable from browser | UFW blocking or dashboard not running | Check `ufw status` and `systemctl status wazuh-dashboard` |
| Filebeat errors in logs | Indexer not ready when Filebeat started | `systemctl restart filebeat` after indexer is confirmed healthy |

---

## What Comes Next

Once this VM is confirmed working:

1. Install Wazuh Agent on `lab-target` (the machine that will generate logs)
2. Install Wazuh Agent on `soc-suricata` (to forward NIDS logs into Wazuh)
3. Install Wazuh Agent on `soc-zeek` (to forward traffic analysis logs)
4. In the Dashboard: navigate to **Agents → Deploy new agent** and follow the guided enrollment

Agent ports that must be reachable from all agent machines to `192.168.10.91`:
- `1514/tcp` — log shipping
- `1515/tcp` — agent registration
