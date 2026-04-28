# 🔬 VM3 — soc-zeek | Zeek Network Analysis Framework
### Installation & Configuration Guide

---

## 📖 What is Zeek?

Zeek (formerly Bro) is a **passive network traffic analyzer**. It sits on the wire, watches all traffic, and generates **structured logs** about everything it sees: connections, DNS queries, HTTP requests, SSL certificates, file transfers, and more.

Where Suricata says *"this looks malicious"*, Zeek says *"here is everything that happened on the network, in detail"*. They complement each other perfectly.

**Working model:** Runs as a standalone daemon on an interface (or mirrored traffic). No agents needed on other hosts — purely passive.

**Pros:**
- Incredibly detailed, structured logs (JSON-ready)
- Protocol-aware: understands HTTP, DNS, TLS, SMB, FTP, SSH, and ~50 more
- Low false-positive noise compared to signature-based tools
- Integrates natively with Wazuh, Elastic, Splunk

**Cons:**
- No active blocking out of the box (detection only, not prevention)
- Needs promiscuous mode / port mirror to see all lab traffic
- High disk usage if logging everything on a busy network

---

## 🖥️ VM Specs

| Property | Value |
|----------|-------|
| VM Name | soc-zeek |
| OS | Ubuntu Server 22.04 LTS |
| IP | 192.168.10.93/24 |
| Interface | enp6s18 |
| CPU | 2 cores |
| RAM | 3–4 GB |
| Disk | 20–30 GB |

---

## 📦 Software Installed

| Package | Purpose |
|---------|---------|
| zeek | Main engine |
| zeekctl | Control tool (start/stop/deploy/status) |
| wazuh-agent 4.7.5 | Log forwarding to Wazuh SIEM |
| postfix | Local mail only (required by zeek package) |

**Log output location:** `/opt/zeek/logs/current/`

Key log files generated:
- `conn.log` — all TCP/UDP connections
- `dns.log` — DNS queries & answers
- `http.log` — HTTP requests
- `ssl.log` — TLS/SSL handshakes
- `files.log` — file transfers
- `weird.log` — protocol anomalies

---

## 🔧 Step-by-Step Installation

---

### STEP 1 — Pre-Install: System Check

```bash
# Check interface name
ip a

# Verify connectivity
ping -c 3 192.168.10.1

# Check disk space
df -h

# Update system
sudo apt update && sudo apt upgrade -y

# Install dependencies
sudo apt install -y curl gnupg2 cmake make gcc g++ flex libfl-dev bison \
  libpcap-dev libssl-dev python3 python3-dev swig zlib1g-dev
```

**Note:** Identify the interface name with your static IP (in this lab: `enp6s18`). You will need it in node.cfg.

---

### STEP 2 — Add Zeek Repository & Install

```bash
# Add GPG key
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | \
  sudo gpg --dearmor -o /usr/share/keyrings/zeek-archive-keyring.gpg

# Add repository
echo "deb [signed-by=/usr/share/keyrings/zeek-archive-keyring.gpg] \
  http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /" | \
  sudo tee /etc/apt/sources.list.d/zeek.list

# Update and install
sudo apt update
sudo apt install -y zeek

# Add Zeek to PATH
echo 'export PATH=/opt/zeek/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Symlinks so sudo works
sudo ln -s /opt/zeek/bin/zeekctl /usr/local/bin/zeekctl
sudo ln -s /opt/zeek/bin/zeek /usr/local/bin/zeek

# Verify
zeek --version
zeekctl --version
```

> ⚠️ During install, Postfix configuration dialog appears:
> - Mail type: **Local only**
> - System mail name: leave as hostname (e.g. `soc-zeek`) → OK

---

### STEP 3 — Configure Zeek (Before First Start!)

#### 3.1 — node.cfg (interface to monitor)

```bash
sudo nano /opt/zeek/etc/node.cfg
```

```ini
[zeek]
type=standalone
host=localhost
interface=enp6s18      ← set your interface name here
```

#### 3.2 — networks.cfg (define local network)

```bash
sudo nano /opt/zeek/etc/networks.cfg
```

Add at the bottom:
```
192.168.10.0/24     Lab network
```

#### 3.3 — zeekctl.cfg (disable mail, set log rotation)

```bash
sudo nano /opt/zeek/etc/zeekctl.cfg
```

```ini
MailTo = root@localhost
SendMail =                        ← leave empty to disable mail
LogRotationInterval = 3600
LogExpireInterval = 7
```

---

### STEP 4 — Enable JSON Log Output

Required for Wazuh/Filebeat integration.

```bash
sudo nano /opt/zeek/share/zeek/site/local.zeek
```

Add at the very bottom:
```zeek
@load policy/tuning/json-logs
redef LogAscii::use_json = T;
```

Verify:
```bash
tail -5 /opt/zeek/share/zeek/site/local.zeek
```

---

### STEP 5 — Deploy & Start Zeek

```bash
# Validate config
sudo zeekctl check

# Install scripts/policies
sudo zeekctl install

# Deploy (starts Zeek)
sudo zeekctl deploy

# Verify status
sudo zeekctl status
```

Expected output:
```
Name         Type       Host          Status    Pid
zeek         standalone localhost     running   XXXX
```

Check logs are generating in JSON format:
```bash
sudo tail -3 /opt/zeek/logs/current/conn.log
# Should show: {"ts":1234567...}
```

---

### STEP 6 — Cronjob + Systemd Service

#### 6.1 — Cronjob for log rotation & crash recovery

```bash
sudo crontab -e
```

Add:
```
*/5 * * * * /opt/zeek/bin/zeekctl cron
```

#### 6.2 — Systemd service for auto-start on boot

```bash
sudo nano /etc/systemd/system/zeek.service
```

```ini
[Unit]
Description=Zeek Network Analysis Framework
After=network.target

[Service]
Type=forking
ExecStart=/opt/zeek/bin/zeekctl deploy
ExecStop=/opt/zeek/bin/zeekctl stop
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable zeek
```

---

### STEP 7 — Fix Log Permissions

Wazuh Agent needs read access to Zeek logs.

```bash
sudo chmod -R 755 /opt/zeek/logs
sudo chmod -R 755 /opt/zeek/spool

# Verify without sudo
tail -3 /opt/zeek/logs/current/conn.log
```

---

### STEP 8 — Install Wazuh Agent

> ⚠️ Agent version MUST be ≤ Manager version. Check manager first:
> `sudo /var/ossec/bin/wazuh-control info` on soc-wazuh → should show server type.

```bash
# Add Wazuh repo
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  sudo gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg \
  --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] \
  https://packages.wazuh.com/4.x/apt/ stable main" | \
  sudo tee /etc/apt/sources.list.d/wazuh.list

sudo apt update

# Install EXACT version matching the manager (in this lab: 4.7.5)
sudo WAZUH_MANAGER="192.168.10.91" WAZUH_AGENT_NAME="soc-zeek" \
  apt install -y wazuh-agent=4.7.5-1

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

> ⚠️ If prompted about wazuh-agent.service file during install → type **Y**

---

### STEP 9 — Configure Wazuh Agent to Read Zeek Logs

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add before `</ossec_config>`:

```xml
<!-- Zeek JSON Logs -->
<localfile>
  <log_format>json</log_format>
  <location>/opt/zeek/logs/current/conn.log</location>
</localfile>

<localfile>
  <log_format>json</log_format>
  <location>/opt/zeek/logs/current/dns.log</location>
</localfile>

<localfile>
  <log_format>json</log_format>
  <location>/opt/zeek/logs/current/http.log</location>
</localfile>

<localfile>
  <log_format>json</log_format>
  <location>/opt/zeek/logs/current/ssl.log</location>
</localfile>

<localfile>
  <log_format>json</log_format>
  <location>/opt/zeek/logs/current/weird.log</location>
</localfile>
```

```bash
sudo systemctl restart wazuh-agent

# Verify connection to manager
sudo grep "Connected" /var/ossec/logs/ossec.log | tail -3
```

Expected: `Connected to the server ([192.168.10.91]:1514/tcp)`

---

### STEP 10 — Verify in Wazuh Dashboard

On **soc-wazuh**:
```bash
sudo /var/ossec/bin/agent_control -l
```

Expected:
```
ID: 001, Name: soc-zeek, IP: any, Active
```

In browser: `https://192.168.10.91` → Agents → soc-zeek should show **Active**.

---

## ⚠️ Known Issues & Fixes

### Issue 1: `sudo zeekctl` — command not found
**Cause:** sudo doesn't inherit user PATH.
**Fix:**
```bash
sudo ln -s /opt/zeek/bin/zeekctl /usr/local/bin/zeekctl
sudo ln -s /opt/zeek/bin/zeek /usr/local/bin/zeek
```

### Issue 2: Wazuh Agent version mismatch
**Error:** `Agent version must be lower or equal to manager version`
**Fix:** Remove current agent, install exact matching version:
```bash
sudo systemctl stop wazuh-agent
sudo apt remove -y wazuh-agent
sudo rm -rf /var/ossec
sudo WAZUH_MANAGER="192.168.10.91" WAZUH_AGENT_NAME="soc-zeek" \
  apt install -y wazuh-agent=4.7.5-1
```

### Issue 3: Wazuh Agent config shows MANAGER_IP placeholder
**Cause:** Fresh install resets ossec.conf.
**Fix:**
```bash
sudo nano /var/ossec/etc/ossec.conf
# Change <address>MANAGER_IP</address>
# To    <address>192.168.10.91</address>
sudo systemctl restart wazuh-agent
```

### Issue 4: wazuh-indexer fails (on soc-wazuh)
**Error:** `Invalid -Xlog option` / `No such file or directory`
**Fix:**
```bash
# Create missing log directory
sudo mkdir -p /var/log/wazuh-indexer
sudo chown -R wazuh-indexer:wazuh-indexer /var/log/wazuh-indexer

# Comment out problematic JVM line
sudo sed -i 's|9-:-Xlog:gc\*.*|#&|' /etc/wazuh-indexer/jvm.options

sudo systemctl start wazuh-indexer
```

### Issue 5: wazuh-manager not enabled on boot
**Fix:**
```bash
sudo systemctl enable wazuh-manager
sudo systemctl enable wazuh-indexer
```

---

## 🔁 Boot Order (After Reboot)

Start in this order on **soc-wazuh**:
```bash
sudo systemctl start wazuh-indexer    # wait ~60 seconds
sudo systemctl start wazuh-manager
sudo systemctl start wazuh-dashboard
```

On **soc-zeek** (auto-starts via systemd):
- zeek (via zeek.service)
- wazuh-agent

---

## ✅ Final Verification Checklist

- [ ] `sudo zeekctl status` → **running**
- [ ] `sudo tail -3 /opt/zeek/logs/current/conn.log` → JSON format
- [ ] `sudo systemctl status wazuh-agent` → **active (running)**
- [ ] `sudo grep "Connected" /var/ossec/logs/ossec.log` → Connected to server
- [ ] Wazuh Dashboard → Agents → soc-zeek → **Active**

---

## 🔗 Integration Flow

```
Network Traffic (enp6s18)
        ↓
    [Zeek VM]
        ↓
  /opt/zeek/logs/current/
  conn.log / dns.log / http.log / ssl.log / weird.log
        ↓
  [Wazuh Agent 4.7.5]
        ↓
  [Wazuh Manager 192.168.10.91]
        ↓
  [Wazuh Dashboard / OpenSearch]
```
