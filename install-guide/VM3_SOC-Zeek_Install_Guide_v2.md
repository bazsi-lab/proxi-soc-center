# 🔬 VM3 — soc-zeek | Zeek Network Analysis Framework
### Installation & Configuration Guide v2 (Optimized)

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

### STEP 0 — Pre-Check on soc-wazuh (Do This First!)

> ⚠️ Before touching soc-zeek, verify the Wazuh Manager version.
> The agent installed on soc-zeek MUST match this version exactly.

SSH into **soc-wazuh** (192.168.10.91):

```bash
sudo /var/ossec/bin/wazuh-control info
```

Expected output:
```
WAZUH_VERSION="v4.7.5"
WAZUH_TYPE="server"
```

Note the version number — you will use it in Step 8.

Also fix the wazuh-indexer JVM issue proactively so it survives reboots:

```bash
# Create missing log directory
sudo mkdir -p /var/log/wazuh-indexer
sudo chown -R wazuh-indexer:wazuh-indexer /var/log/wazuh-indexer

# Comment out the broken -Xlog line in JVM options
sudo sed -i 's|9-:-Xlog:gc\*,gc+age=trace,safepoint:file=/var/log/wazuh-indexer/gc.log:utctime,pid,tags:filecount=32,filesize=.*|#&|' \
  /etc/wazuh-indexer/jvm.options

# Verify fix
sudo grep "Xlog" /etc/wazuh-indexer/jvm.options
# Should show the line prefixed with #

# Make sure manager and indexer are enabled on boot
sudo systemctl enable wazuh-manager
sudo systemctl enable wazuh-indexer
sudo systemctl enable wazuh-dashboard
```

Now switch to **soc-zeek** for all remaining steps.

---

### STEP 1 — Pre-Install: System Check

```bash
# Check interface name — note the one with your static IP
ip a

# Verify connectivity
ping -c 3 192.168.10.1

# Check disk space — need at least 15 GB free
df -h

# Update system
sudo apt update && sudo apt upgrade -y

# Install dependencies
sudo apt install -y curl gnupg2 cmake make gcc g++ flex libfl-dev bison \
  libpcap-dev libssl-dev python3 python3-dev swig zlib1g-dev
```

> Interface in this lab: **enp6s18** — adjust if different in your environment.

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
```

> ⚠️ During install a **Postfix configuration dialog** appears:
> - Mail type → select **Local only** (arrow keys to navigate)
> - System mail name → leave as hostname (`soc-zeek`) → OK

```bash
# Add Zeek to PATH permanently
echo 'export PATH=/opt/zeek/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Create symlinks so sudo also finds zeekctl/zeek
sudo ln -s /opt/zeek/bin/zeekctl /usr/local/bin/zeekctl
sudo ln -s /opt/zeek/bin/zeek /usr/local/bin/zeek

# Verify install
zeek --version
zeekctl --version
```

---

### STEP 3 — Configure Zeek (Before First Start!)

> ⚠️ Always configure before running `zeekctl deploy` — wrong interface = silent failure.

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
# Validate config — always run before deploy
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

### STEP 6 — Fix Log Permissions

Wazuh Agent needs read access to Zeek logs.

```bash
sudo chmod -R 755 /opt/zeek/logs
sudo chmod -R 755 /opt/zeek/spool

# Verify without sudo — must work
tail -3 /opt/zeek/logs/current/conn.log
```

---

### STEP 7 — Cronjob + Systemd Service

#### 7.1 — Cronjob for log rotation & crash recovery

```bash
sudo crontab -e
```

Add:
```
*/5 * * * * /opt/zeek/bin/zeekctl cron
```

#### 7.2 — Systemd service for auto-start on boot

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

### STEP 8 — Install Wazuh Agent

> ⚠️ Use the EXACT version from Step 0 (in this lab: **4.7.5**).
> Installing a newer version = connection refused by manager.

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

# Install EXACT version matching manager
sudo WAZUH_MANAGER="192.168.10.91" WAZUH_AGENT_NAME="soc-zeek" \
  apt install -y wazuh-agent=4.7.5-1
```

> ⚠️ If prompted about `wazuh-agent.service` file during install → type **Y** and Enter.

```bash
# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

---

### STEP 9 — Verify & Fix Agent Config

> ⚠️ Fresh installs sometimes reset the manager IP back to `MANAGER_IP` placeholder.
> Always verify immediately after install.

```bash
# Check the address is correct — must NOT show MANAGER_IP
sudo grep -A3 "<server>" /var/ossec/etc/ossec.conf
```

Expected:
```xml
<server>
  <address>192.168.10.91</address>
  <port>1514</port>
  <protocol>tcp</protocol>
```

If it shows `MANAGER_IP` instead, fix it:
```bash
sudo nano /var/ossec/etc/ossec.conf
# Find <address>MANAGER_IP</address>
# Change to <address>192.168.10.91</address>
sudo systemctl restart wazuh-agent
```

Verify connection:
```bash
sudo grep "Connected" /var/ossec/logs/ossec.log | tail -3
```

Expected: `Connected to the server ([192.168.10.91]:1514/tcp)`

---

### STEP 10 — Configure Wazuh Agent to Read Zeek Logs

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
sudo systemctl status wazuh-agent
```

---

### STEP 11 — Verify in Wazuh Dashboard

On **soc-wazuh**:
```bash
sudo /var/ossec/bin/agent_control -l
```

Expected:
```
ID: 000, Name: soc-wazuh (server), IP: 127.0.0.1, Active/Local
ID: 001, Name: soc-zeek,           IP: any,        Active
```

In browser: `https://192.168.10.91` → **Agents** → soc-zeek → **Active** ✅

---

## 🔁 Boot Order (After Every Reboot)

### On soc-wazuh — start in this order:

```bash
sudo systemctl start wazuh-indexer     # wait ~60 seconds before next
sudo systemctl start wazuh-manager
sudo systemctl start wazuh-dashboard
```

### On soc-zeek — auto-starts via systemd:
- `zeek.service` → zeekctl deploy
- `wazuh-agent.service` → connects to manager

---

## ✅ Final Verification Checklist

- [ ] `sudo zeekctl status` → **running**
- [ ] `sudo tail -3 /opt/zeek/logs/current/conn.log` → JSON format `{"ts":...}`
- [ ] `sudo systemctl status wazuh-agent` → **active (running)**
- [ ] `sudo grep "Connected" /var/ossec/logs/ossec.log` → Connected to server
- [ ] On soc-wazuh: `sudo /var/ossec/bin/agent_control -l` → soc-zeek **Active**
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
  [Wazuh Manager 192.168.10.91:1514]
        ↓
  [Wazuh Indexer → Dashboard]
        ↓
  https://192.168.10.91
```
