# VM5 — Shuffle SOAR
## Complete Install Documentation
### SOC Homelab — ACP Junior Security Engineer Lab

---

## What is Shuffle?

Shuffle is an open-source SOAR platform (Security Orchestration, Automation & Response).
It allows you to build visual workflows that automate repetitive SOC tasks.

Example use case:
- Wazuh fires an SSH brute force alert
- Shuffle catches it via webhook
- Shuffle automatically creates a ticket, sends a notification, or blocks the IP

How it works:
- Browser-based drag & drop workflow editor
- Connects to external tools via HTTP, webhooks, or built-in app integrations (Wazuh, VirusTotal, email, etc.)
- Each "App" runs as its own container spawned dynamically by the Orborus worker
- Trigger types: Webhook, Schedule, Email, or another workflow

Pros:
- Free and open-source
- Visual interface — easy to understand for juniors
- Native Wazuh integration
- Active community with many pre-built apps

Cons:
- Requires container runtime (adds complexity)
- Can be RAM-hungry with many running workflows
- Self-hosted = you manage updates and security yourself

---

## Runtime Choice — Why Podman + Systemd Quadlets

Shuffle's official documentation uses Docker Compose. We do NOT use that here.

Reason: Docker Compose is not enterprise-grade. It has no proper OS integration,
relies on a background Docker daemon, and is not how Red Hat/enterprise Linux
manages containers. The ACP job explicitly lists Red Hat & Debian server management.

We use Podman + Systemd Quadlets instead:
- No Docker daemon — Podman is daemonless
- Each container is a systemd unit file (.container)
- systemd owns the full lifecycle: start, stop, restart, boot persistence
- `systemctl status shuffle-backend` works like any other service
- This is the official Red Hat/enterprise approach to container management
- Rootful setup for simplicity in lab environment

---

## VM Specifications

```
VM Name:    soc-shuffle
IP:         192.168.10.94/24
Gateway:    192.168.10.1
OS:         Ubuntu Server 22.04.5 LTS (jammy)
Kernel:     5.15.0-176-generic x86_64
CPU:        2 cores
RAM:        4 GB (3.4 GB available after OS)
Storage:    ~38 GB
Swap:       4 GB
Hostname:   soc-shuffle
User:       intruder (UID 1000)
```

---

## Container Stack Overview

```
Podman (runtime, version 4.6.2)
│
├── shuffle-opensearch    Database / storage backend
│                         Image: docker.io/opensearchproject/opensearch:2.11.0
│                         Port:  9200
│                         Data:  /opt/shuffle/shuffle-database
│
├── shuffle-backend       Core API and logic
│                         Image: ghcr.io/shuffle/shuffle-backend:latest
│                         Port:  5001
│
├── shuffle-frontend      Web UI (React, served via nginx)
│                         Image: ghcr.io/shuffle/shuffle-frontend:latest
│                         Port:  3001 (external) → 80 (internal)
│
└── shuffle-orborus       Worker — spawns app containers dynamically
                          Image: ghcr.io/shuffle/shuffle-orborus:latest
                          Needs: Podman socket mounted
```

All containers share a Podman bridge network named `shuffle`.
Container DNS resolution is handled by `aardvark-dns` — containers find
each other by name (e.g. `shuffle-opensearch:9200`).

Orborus also pulls and runs `docker.io/frikky/shuffle:tenzir` automatically
on first start. This is a built-in worker component — expected behavior.

---

## File Structure

```
/opt/shuffle/
├── shuffle-database/        OpenSearch persistent data (owned by UID 1000)
├── shuffle-apps/            Downloaded workflow apps (owned by intruder)
└── .env                     Shared environment variables

/etc/containers/systemd/
├── shuffle.network          Podman bridge network definition
├── shuffle-opensearch.container
├── shuffle-backend.container
├── shuffle-frontend.container
└── shuffle-orborus.container
```

---

## Known Issues & Lessons Learned

### Issue 1 — Podman version on Ubuntu 22.04
Ubuntu 22.04 ships Podman 3.4.x via default apt repos.
Systemd Quadlets require Podman 4.4+.
**Fix:** Install Podman from the Kubic repository (see Step 1).

### Issue 2 — shuffle.network unsupported key
First attempt used `NetworkName=shuffle` inside the .network file.
Podman 4.6 does NOT support the `NetworkName` key in Quadlet network units.
The network name is derived automatically from the filename.
**Fix:** Remove `NetworkName=shuffle` — keep only `Driver=bridge`.

### Issue 3 — systemctl enable fails on Quadlet units
Quadlet-generated units live in `/run/systemd/generator/` and are transient.
Running `systemctl enable --now shuffle-opensearch` throws:
`Failed to enable unit: Unit is transient or generated.`
**Fix:** Use `systemctl start` instead. Boot persistence is already handled
by `WantedBy=multi-user.target` in the .container file — no explicit enable needed.

### Issue 4 — OpenSearch image short name warning
Using `Image=opensearchproject/opensearch:2.11.0` triggers a registry
ambiguity prompt during image pull (multiple registries offer this image).
**Fix:** Always use the full registry path:
`Image=docker.io/opensearchproject/opensearch:2.11.0`

### Issue 5 — OpenSearch startup time
OpenSearch takes 30–90 seconds to reach GREEN health status on first start.
Starting shuffle-backend before OpenSearch is ready causes connection errors.
These errors are non-fatal — backend retries automatically.
**Fix:** Start OpenSearch first, watch logs until GREEN, then start the rest.

### Issue 6 — Backend ERROR messages after reboot
After every reboot, the backend logs show OpenSearch connection errors
for approximately 60 seconds while OpenSearch warms up.
This is NORMAL — not a problem. Backend retries and recovers automatically.

### Issue 7 — Orborus tenzir errors
Orborus logs show errors about a TCP syslog pipeline on first start.
This is NORMAL — Orborus is trying to configure a Wazuh integration
that has not been set up yet. Will be addressed in the integration phase.

---

## Step-by-Step Install Guide

---

### Step 0 — Pre-flight Checks

Verify the system before touching anything.

```bash
# Check OS
lsb_release -a
# Expected: Ubuntu 22.04.x LTS

# Check available RAM — need minimum 3 GB free
free -h

# Check ports are free — must return nothing
ss -tlnp | grep -E '3001|5001|9200'

# Check static IP
ip a | grep 192.168
# Expected: 192.168.10.94/24

# Check internet access
curl -I https://ghcr.io
# Expected: HTTP/2 405 (normal — registry is reachable)

# Full system update
sudo apt update && sudo apt upgrade -y

# Reboot if kernel was updated
sudo reboot
```

---

### Step 1 — Install Podman 4.x from Kubic Repository

Do NOT use `sudo apt install podman` directly on Ubuntu 22.04 —
that gives version 3.4.x which does not support Quadlets.

```bash
# Install prerequisites
sudo apt install -y curl wget gnupg2

# Load OS variables
. /etc/os-release

# Add Kubic repository
echo "deb https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/unstable/xUbuntu_${VERSION_ID}/ /" \
  | sudo tee /etc/apt/sources.list.d/kubic-podman.list

# Add GPG key
wget -qO- "https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/unstable/xUbuntu_${VERSION_ID}/Release.key" \
  | sudo gpg --dearmor \
  | sudo tee /etc/apt/trusted.gpg.d/kubic-podman.gpg > /dev/null

# Install Podman and dependencies
sudo apt update
sudo apt install -y podman slirp4netns aardvark-dns

# Verify version — must be 4.x or higher
podman --version

# Test rootless works
podman run --rm hello-world
```

---

### Step 2 — Kernel Tuning (OpenSearch Requirement)

OpenSearch refuses to start without this. Always required regardless of runtime.

```bash
# Apply immediately
sudo sysctl -w vm.max_map_count=262144

# Make permanent across reboots
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf

# Verify
grep max_map_count /etc/sysctl.conf
sysctl vm.max_map_count
# Both must show: vm.max_map_count = 262144
```

---

### Step 3 — Directory Structure and Permissions

```bash
# Create directories
sudo mkdir -p /opt/shuffle/shuffle-database
sudo mkdir -p /opt/shuffle/shuffle-apps

# OpenSearch runs as UID 1000 inside container
# On this system intruder = UID 1000, so ls shows username not number
sudo chown -R 1000:1000 /opt/shuffle/shuffle-database

# Apps directory owned by your user
sudo chown -R $USER:$USER /opt/shuffle/shuffle-apps

# Verify
ls -la /opt/shuffle/
# Expected:
# drwxr-xr-x  intruder intruder  shuffle-apps
# drwxr-xr-x  intruder intruder  shuffle-database
```

---

### Step 4 — Create Environment File

```bash
sudo nano /opt/shuffle/.env
```

Paste the following:

```ini
# OpenSearch
OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m
discovery.type=single-node
DISABLE_SECURITY_PLUGIN=true

# Shuffle connection to OpenSearch
DATASTORE_EMULATOR_HOST=shuffle-opensearch:9200
SHUFFLE_OPENSEARCH_URL=http://shuffle-opensearch:9200

# Shuffle admin credentials
SHUFFLE_DEFAULT_USERNAME=admin
SHUFFLE_DEFAULT_PASSWORD=changeme123
SHUFFLE_DEFAULT_APIKEY=

# Orborus config
SHUFFLE_APP_HOTLOAD_FOLDER=/shuffle-apps
BASE_URL=http://192.168.10.94:5001
SHUFFLE_ORBORUS_EXECUTION_TIMEOUT=60
SHUFFLE_CONTAINER_AUTO_UPDATE=false
```

Verify:
```bash
sudo cat /opt/shuffle/.env
```

---

### Step 5 — Create Systemd Quadlet Unit Files

Create the directory:
```bash
sudo mkdir -p /etc/containers/systemd
```

#### File 1 — shuffle.network

```bash
sudo nano /etc/containers/systemd/shuffle.network
```

```ini
[Network]
Driver=bridge
```

IMPORTANT: Do NOT add NetworkName= here. Podman 4.6 derives the name
from the filename automatically. Adding NetworkName causes a parse error
and the network unit will not be generated.

---

#### File 2 — shuffle-opensearch.container

```bash
sudo nano /etc/containers/systemd/shuffle-opensearch.container
```

```ini
[Unit]
Description=Shuffle OpenSearch Database
After=network-online.target

[Container]
Image=docker.io/opensearchproject/opensearch:2.11.0
ContainerName=shuffle-opensearch
Network=shuffle.network
Volume=/opt/shuffle/shuffle-database:/usr/share/opensearch/data:Z
EnvironmentFile=/opt/shuffle/.env
PublishPort=9200:9200

[Service]
Restart=always
TimeoutStartSec=120

[Install]
WantedBy=multi-user.target
```

IMPORTANT: Use the full image path `docker.io/opensearchproject/opensearch:2.11.0`.
Short names trigger a registry selection prompt and cause systemd start failures.

---

#### File 3 — shuffle-backend.container

```bash
sudo nano /etc/containers/systemd/shuffle-backend.container
```

```ini
[Unit]
Description=Shuffle Backend
After=network-online.target shuffle-opensearch.service

[Container]
Image=ghcr.io/shuffle/shuffle-backend:latest
ContainerName=shuffle-backend
Network=shuffle.network
Volume=/opt/shuffle/shuffle-apps:/shuffle-apps:Z
EnvironmentFile=/opt/shuffle/.env
PublishPort=5001:5001

[Service]
Restart=always
TimeoutStartSec=120

[Install]
WantedBy=multi-user.target
```

---

#### File 4 — shuffle-frontend.container

```bash
sudo nano /etc/containers/systemd/shuffle-frontend.container
```

```ini
[Unit]
Description=Shuffle Frontend UI
After=network-online.target shuffle-backend.service

[Container]
Image=ghcr.io/shuffle/shuffle-frontend:latest
ContainerName=shuffle-frontend
Network=shuffle.network
EnvironmentFile=/opt/shuffle/.env
PublishPort=3001:80

[Service]
Restart=always
TimeoutStartSec=120

[Install]
WantedBy=multi-user.target
```

---

#### File 5 — shuffle-orborus.container

```bash
sudo nano /etc/containers/systemd/shuffle-orborus.container
```

```ini
[Unit]
Description=Shuffle Orborus Worker
After=network-online.target shuffle-backend.service

[Container]
Image=ghcr.io/shuffle/shuffle-orborus:latest
ContainerName=shuffle-orborus
Network=shuffle.network
EnvironmentFile=/opt/shuffle/.env
Volume=/run/podman/podman.sock:/var/run/docker.sock:Z

[Service]
Restart=always
TimeoutStartSec=120

[Install]
WantedBy=multi-user.target
```

IMPORTANT: Orborus thinks it is talking to Docker but receives the Podman socket.
The path /run/podman/podman.sock is the rootful socket — must match what
we enable in Step 6.

---

Verify all 5 files exist:
```bash
ls -la /etc/containers/systemd/
# Expected:
# shuffle.network
# shuffle-opensearch.container
# shuffle-backend.container
# shuffle-frontend.container
# shuffle-orborus.container
```

---

### Step 6 — Enable Podman Socket

Required for Orborus to spawn app containers at workflow runtime.

```bash
# Enable and start rootful podman socket
sudo systemctl enable --now podman.socket

# Verify socket exists
sudo systemctl status podman.socket
ls -la /run/podman/podman.sock
# Expected: srw-rw---- root podman /run/podman/podman.sock
```

---

### Step 7 — Pull All Images

Pull before starting services to avoid timeout issues on first start.
Always use sudo — images must be available to the root-level systemd services.

```bash
sudo podman pull docker.io/opensearchproject/opensearch:2.11.0
sudo podman pull ghcr.io/shuffle/shuffle-backend:latest
sudo podman pull ghcr.io/shuffle/shuffle-frontend:latest
sudo podman pull ghcr.io/shuffle/shuffle-orborus:latest

# Verify all 4 images present
sudo podman images
```

When pulling opensearch, if prompted to select a registry:
Select docker.io/opensearchproject/opensearch:2.11.0

---

### Step 8 — Reload systemd and Verify Unit Generation

```bash
sudo systemctl daemon-reload

# Verify all 5 units were generated (including network)
ls -la /run/systemd/generator/shuffle*
# Expected — 5 files:
# shuffle-network.service
# shuffle-opensearch.service
# shuffle-backend.service
# shuffle-frontend.service
# shuffle-orborus.service

# Check for Quadlet errors
sudo journalctl -b -e | grep -i quadlet
# Should show no errors after fixes
```

If shuffle-network.service is missing from the generator output,
the .network file has a syntax error — re-check Step 5 File 1.

---

### Step 9 — Start Services (Correct Order)

Do NOT use `systemctl enable --now` — Quadlet units are transient/generated
and cannot be enabled. Use `systemctl start` instead.
Boot persistence is already handled by WantedBy=multi-user.target.

```bash
# Start OpenSearch FIRST
sudo systemctl start shuffle-opensearch

# Watch logs — wait for GREEN health status (30-90 seconds)
sudo journalctl -u shuffle-opensearch -f
# Wait for:
# Cluster health status changed from [YELLOW] to [GREEN]
# Then press CTRL+C

# Start remaining services
sudo systemctl start shuffle-backend
sudo systemctl start shuffle-frontend
sudo systemctl start shuffle-orborus
```

---

### Step 10 — Verify Everything Running

```bash
# Check all 4 systemd services
sudo systemctl status shuffle-opensearch shuffle-backend shuffle-frontend shuffle-orborus --no-pager

# Check containers via Podman
sudo podman ps
# Expected — 5 containers (tenzir-node appears automatically, this is normal):
# shuffle-opensearch   Up
# shuffle-backend      Up
# shuffle-frontend     Up
# shuffle-orborus      Up
# tenzir-node          Up (healthy)

# Check logs if anything looks wrong
sudo journalctl -u shuffle-backend -f
sudo journalctl -u shuffle-opensearch -f
```

---

### Step 11 — Open Firewall

```bash
sudo ufw allow 3001/tcp comment "Shuffle UI"
sudo ufw allow 5001/tcp comment "Shuffle Backend"
sudo ufw status
```

---

### Step 12 — First Login

Open browser:
```
http://192.168.10.94:3001
```

Credentials:
```
Username: admin
Password: changeme123
```

After login verify:
- Logged in as admin (top left)
- Apps tab shows default apps
- Workflows tab is empty (clean install)
- No persistent red error banners

---

### Step 13 — Reboot Persistence Test

```bash
sudo reboot
```

After reboot SSH back in and verify:
```bash
sudo podman ps
sudo systemctl status shuffle-opensearch shuffle-backend shuffle-frontend shuffle-orborus --no-pager
```

All containers must be back up automatically without any manual intervention.

---

## Daily Operations Reference

```bash
# Status
sudo systemctl status shuffle-opensearch
sudo systemctl status shuffle-backend
sudo systemctl status shuffle-frontend
sudo systemctl status shuffle-orborus
sudo podman ps

# Start / Stop / Restart individual service
sudo systemctl start shuffle-backend
sudo systemctl stop shuffle-backend
sudo systemctl restart shuffle-backend

# Live logs
sudo journalctl -u shuffle-opensearch -f
sudo journalctl -u shuffle-backend -f
sudo journalctl -u shuffle-orborus -f

# Resource usage
sudo podman stats

# Stop everything
sudo systemctl stop shuffle-orborus
sudo systemctl stop shuffle-frontend
sudo systemctl stop shuffle-backend
sudo systemctl stop shuffle-opensearch
```

---

## Service Endpoints

```
Web UI:         http://192.168.10.94:3001
Backend API:    http://192.168.10.94:5001
OpenSearch:     http://192.168.10.94:9200
```

---

## Integration (Future — Phase 5)

To connect Wazuh → Shuffle:

1. In Shuffle: create a Webhook trigger → copy the webhook URL
2. In Wazuh: add custom integration in `/var/ossec/etc/ossec.conf`:

```xml
<integration>
  <name>shuffle</name>
  <hook_url>http://192.168.10.94:5001/api/v1/hooks/WEBHOOK_ID</hook_url>
  <alert_level>3</alert_level>
  <alert_format>json</alert_format>
</integration>
```

3. Restart Wazuh manager: `sudo systemctl restart wazuh-manager`
4. Trigger a test alert (SSH brute force) → watch it appear in Shuffle

---

## Lab Network Reference

```
192.168.10.91   soc-wazuh       Wazuh SIEM
192.168.10.92   soc-suricata    Suricata NIDS
192.168.10.93   soc-zeek        Zeek Network Analysis
192.168.10.94   soc-shuffle     Shuffle SOAR  ← this VM
192.168.10.95   soc-openvas     OpenVAS Vulnerability Scanner (next)
```
