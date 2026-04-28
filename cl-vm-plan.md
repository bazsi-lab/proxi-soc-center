# 🧪 SOC HOMELAB BUILD PLAN (FINAL)

👉 Goal: Build a realistic Junior SOC environment (ACP-level)
👉 Architecture: Multi-VM, modular, reproducible
👉 Primary Host: Proxmox (Ryzen 3700x, 32GB RAM, 500GB SSD)
👉 Secondary: dellb / dellc for lab-target (flexible)
👉 Ansible: operated from existing k8 lab node (dellb/dellc)
👉 Monitoring: handled by existing k8/k3 project

---

## 📋 VM PLAN — MASTER TABLE

| # | VM Name          | Tool                       | Category           | Distro              | RAM  | CPU | Disk  | Reason                                                 | Install Docs                                                                  |
| - | ---------------- | -------------------------- | ------------------ | ------------------- | ---- | --- | ----- | ------------------------------------------------------ | ----------------------------------------------------------------------------- |
| 1 | `soc-wazuh`    | Wazuh                      | SIEM               | Ubuntu Server 22.04 | 8 GB | 4   | 80 GB | Official one-liner installer, best supported distro    | [Install](https://documentation.wazuh.com/current/installation-guide/index.html) |
| 2 | `soc-suricata` | Suricata                   | NIDS               | Ubuntu Server 22.04 | 4 GB | 2   | 30 GB | Official PPA, single command install                   | [Install](https://suricata.io/download/)                                         |
| 3 | `soc-zeek`     | Zeek                       | Network Analysis   | Ubuntu Server 22.04 | 4 GB | 2   | 30 GB | Official apt repo, cleanest setup                      | [Install](https://zeek.org/get-zeek/)                                            |
| 4 | `soc-openvas`  | OpenVAS (GVM)              | Vulnerability Mgmt | Kali Linux          | 6 GB | 2   | 50 GB | `apt install gvm`— zero friction                    | [Install](https://www.kali.org/tools/gvm/)                                       |
| 5 | `soc-shuffle`  | Shuffle                    | SOAR               | Ubuntu Server 22.04 | 4 GB | 2   | 30 GB | Docker Compose, official docs target Ubuntu            | [Install](https://shuffler.io/docs/install)                                      |
| 6 | `lab-target`   | SSH / Apache / Wazuh Agent | Attack Target      | Rocky Linux 9       | 2 GB | 2   | 20 GB | Red Hat skills (ACP req.), free, Wazuh agent supported | [Rocky](https://rockylinux.org/download)                                         |

**Total on Proxmox: ~28 GB RAM / 12–14 cores / ~240 GB disk**
*(lab-target can optionally run on dellb or dellc to save Proxmox RAM)*

---

# 🖥️ INFRASTRUCTURE OVERVIEW

| Host                 | Role               | What runs there                                             |
| -------------------- | ------------------ | ----------------------------------------------------------- |
| Proxmox              | Primary hypervisor | soc-wazuh, soc-suricata, soc-zeek, soc-openvas, soc-shuffle |
| dellb or dellc       | Flexible           | lab-target (optional, move off Proxmox)                     |
| k8 lab (dellb/dellc) | Already exists     | Ansible control node, Monitoring stack                      |

---

# 🌐 NETWORK SETUP

* [ ] Internal lab network: `192.168.100.0/24`
* [ ] All SOC VMs on same internal bridge (vmbr1 on Proxmox)
* [ ] NAT on vmbr0 for internet access (updates, feed downloads)
* [ ] Suggested IP plan:

| VM           | IP              |
| ------------ | --------------- |
| soc-wazuh    | 192.168.100.10  |
| soc-suricata | 192.168.100.20  |
| soc-zeek     | 192.168.100.30  |
| soc-openvas  | 192.168.100.40  |
| soc-shuffle  | 192.168.100.50  |
| lab-target   | 192.168.100.100 |

---

# 🧱 VM DETAIL

## 1️⃣ SIEM — WAZUH SERVER

* [ ] VM Name: `soc-wazuh`
* [ ] OS: **Ubuntu Server 22.04 LTS**
* [ ] CPU: 4 cores | RAM: 8 GB | Storage: 80 GB
* [ ] IP: `192.168.100.10`

### Install:

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
bash wazuh-install.sh -a
```

### Configure:

* [ ] Agent enrollment (all other VMs)
* [ ] Log ingestion rules
* [ ] Basic alert rules (SSH brute force, failed logins)

### Links:

* [Wazuh Install Guide](https://documentation.wazuh.com/current/installation-guide/index.html)
* [Wazuh Agent Enrollment](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/index.html)

---

## 2️⃣ NIDS — SURICATA

* [ ] VM Name: `soc-suricata`
* [ ] OS: **Ubuntu Server 22.04**
* [ ] CPU: 2 cores | RAM: 4 GB | Storage: 30 GB
* [ ] IP: `192.168.100.20`

### Install:

```bash
add-apt-repository ppa:oisf/suricata-stable
apt install suricata -y
```

### Configure:

* [ ] Interface monitoring (`af-packet`)
* [ ] Emerging Threats ruleset (`suricata-update`)
* [ ] EVE JSON log output → forward to Wazuh
* [ ] Wazuh Agent installed

### Links:

* [Suricata Docs](https://docs.suricata.io/)
* [Emerging Threats Rules](https://rules.emergingthreats.net/)

---

## 3️⃣ NETWORK ANALYSIS — ZEEK

* [ ] VM Name: `soc-zeek`
* [ ] OS: **Ubuntu Server 22.04**
* [ ] CPU: 2 cores | RAM: 4 GB | Storage: 30 GB
* [ ] IP: `192.168.100.30`

### Install:

```bash
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' \
  | tee /etc/apt/sources.list.d/security:zeek.list
apt install zeek -y
```

### Configure:

* [ ] Interface monitoring
* [ ] Log generation (conn.log, dns.log, http.log)
* [ ] Forward logs to Wazuh
* [ ] Wazuh Agent installed

### Scenario:

* [ ] Port scan → Zeek detects → log → Wazuh alert

### Links:

* [Zeek Docs](https://docs.zeek.org/)
* [Zeek + Wazuh Integration](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-network-anomaly-zeek.html)

---

## 4️⃣ VULNERABILITY SCANNER — OPENVAS

* [ ] VM Name: `soc-openvas`
* [ ] OS: **Kali Linux** (latest)
* [ ] CPU: 2 cores | RAM: 6 GB | Storage: 50 GB
* [ ] IP: `192.168.100.40`

### Install:

```bash
apt update && apt install gvm -y
gvm-setup
gvm-check-setup
```

### Configure:

* [ ] Feed update (`greenbone-feed-sync`)
* [ ] Scan profile: Full and Fast
* [ ] Target: `lab-target` (192.168.100.100)

### Links:

* [GVM on Kali](https://www.kali.org/tools/gvm/)
* [Greenbone Docs](https://greenbone.github.io/docs/latest/)

---

## 5️⃣ SOAR — SHUFFLE

* [ ] VM Name: `soc-shuffle`
* [ ] OS: **Ubuntu Server 22.04**
* [ ] CPU: 2 cores | RAM: 4 GB | Storage: 30 GB
* [ ] IP: `192.168.100.50`

### Install:

```bash
apt install docker.io docker-compose -y
git clone https://github.com/Shuffle/Shuffle
cd Shuffle && docker-compose up -d
```

### Configure:

* [ ] Webhook trigger from Wazuh alert
* [ ] Basic workflow: Alert → Notify / Log / Action
* [ ] Connect to Wazuh API

### Links:

* [Shuffle Install](https://shuffler.io/docs/install)
* [Wazuh + Shuffle Integration](https://documentation.wazuh.com/current/proof-of-concept-guide/soar-shuffle-wazuh.html)

---

## 6️⃣ ATTACK TARGET

* [ ] VM Name: `lab-target`
* [ ] OS: **Rocky Linux 9** (Red Hat skills — ACP requirement)
* [ ] CPU: 2 cores | RAM: 2 GB | Storage: 20 GB
* [ ] IP: `192.168.100.100`
* [ ] Host: Proxmox OR dellb/dellc (flexible)

### Install:

```bash
dnf install -y openssh-server httpd
systemctl enable --now sshd httpd
# Wazuh Agent:
rpm --import https://packages.wazuh.com/key/GPG-KEY-WAZUH
dnf install wazuh-agent -y
```

### Use:

* [ ] SSH brute force target (hydra from attacker)
* [ ] Apache log generation
* [ ] Wazuh Agent → reports to soc-wazuh
* [ ] OpenVAS scan target

### Red Hat skills practiced here:

* `dnf`, `firewall-cmd`, `systemctl`, `journalctl`, `semanage`

### Links:

* [Rocky Linux 9](https://rockylinux.org/download)
* [Wazuh Agent on RHEL/Rocky](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-rpm.html)

---

# 🔗 INTEGRATION TASKS

* [ ] Install Wazuh agent on:
  * [ ] `lab-target`
  * [ ] `soc-suricata`
  * [ ] `soc-zeek`
* [ ] Suricata EVE JSON logs → Wazuh
* [ ] Zeek logs → Wazuh
* [ ] Wazuh alert → Shuffle webhook trigger
* [ ] OpenVAS scan `lab-target` → manual analysis

---

# 🧪 TEST SCENARIOS (MANDATORY)

## 🔐 Security Events

* [ ] SSH brute force with `hydra` → detect in Wazuh
* [ ] Failed login flood → Wazuh alert → Shuffle workflow triggered
* [ ] Port scan with `nmap` → Zeek detects → Wazuh correlated alert

## 🐚 Scripting Tasks

* [ ] Bash: parse `/var/ossec/logs/alerts/alerts.json` → count alerts by rule
* [ ] Python: Wazuh REST API → pull last 10 alerts → print summary
* [ ] Ansible (from k8 node): patch all SOC VMs in one playbook

## 📊 Monitoring (via k8/k3 stack)

* [ ] CPU spike on lab-target during attack
* [ ] Service down alert (stop httpd → detect)

## ⚙️ Automation (Ansible from k8 node)

* [ ] Playbook: install + start httpd on lab-target
* [ ] Playbook: patch all VMs (`dnf update` / `apt upgrade`)
* [ ] Playbook: deploy Wazuh agent across all targets

---

# 🎯 PROGRESSION PLAN

## Phase 1 — Base Setup

* [ ] All VMs created on Proxmox
* [ ] OS installed, SSH working
* [ ] Network bridge configured, IPs set

## Phase 2 — Core SOC

* [ ] Wazuh running, dashboard accessible
* [ ] Agents connected from lab-target, suricata, zeek

## Phase 3 — Detection

* [ ] Suricata EVE logs visible in Wazuh
* [ ] Zeek logs visible in Wazuh
* [ ] SSH brute force → real alert in dashboard

## Phase 4 — Automation

* [ ] Ansible playbooks running from k8 node
* [ ] Patch playbook tested
* [ ] Service deploy playbook tested

## Phase 5 — Advanced

* [ ] Shuffle workflow: alert → automated action
* [ ] OpenVAS scan → vulnerability identified
* [ ] Full incident: attack → detect → respond → document

---

# 📦 ALL DOWNLOAD LINKS

| Tool          | Download                                       | Docs                                                                       |
| ------------- | ---------------------------------------------- | -------------------------------------------------------------------------- |
| Wazuh         | [packages.wazuh.com](https://packages.wazuh.com)  | [docs](https://documentation.wazuh.com/current/installation-guide/index.html) |
| Suricata      | [suricata.io](https://suricata.io/download/)      | [docs](https://docs.suricata.io/)                                             |
| Zeek          | [zeek.org](https://zeek.org/get-zeek/)            | [docs](https://docs.zeek.org/)                                                |
| OpenVAS/GVM   | [kali gvm](https://www.kali.org/tools/gvm/)       | [docs](https://greenbone.github.io/docs/latest/)                              |
| Shuffle       | [shuffler.io](https://shuffler.io)                | [docs](https://shuffler.io/docs/install)                                      |
| Rocky Linux 9 | [rockylinux.org](https://rockylinux.org/download) | [docs](https://docs.rockylinux.org/)                                          |
| Kali Linux    | [kali.org](https://www.kali.org/get-kali/)        | [docs](https://www.kali.org/docs/)                                            |

---

# 🚀 END GOAL

You can:

* [ ] Explain full SOC architecture (all 5 components)
* [ ] Show real alert: attack → detection → dashboard
* [ ] Demonstrate Ansible automation (from k8 node)
* [ ] Run OpenVAS scan and interpret results
* [ ] Trigger Shuffle workflow from Wazuh alert
* [ ] Operate Rocky Linux (Red Hat/dnf/systemctl/firewall-cmd)
* [ ] Troubleshoot any component live

👉 This = **job-ready for Junior Security Engineer (ACP level)**
