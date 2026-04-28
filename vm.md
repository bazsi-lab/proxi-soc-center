# 🧪 SOC HOMELAB BUILD PLAN (BASELINE)

👉 Goal: Build a realistic Junior SOC environment (ACP-level)
👉 Architecture: Multi-VM, modular, reproducible

---

# 🖥️ HOST REQUIREMENTS (MINIMUM)

- [ ] CPU: 8 cores (recommended 12+)
- [ ] RAM: 32 GB (absolute minimum 24 GB)
- [ ] Storage: 250–500 GB SSD
- [ ] Hypervisor installed:
  - [ ] Proxmox (recommended) OR
  - [ ] VMware Workstation / VirtualBox

---

# 🌐 NETWORK SETUP

- [ ] Internal lab network (e.g. `192.168.100.0/24`)
- [ ] All VMs connected to same internal network
- [ ] Optional: NAT access for updates

---

# 🧱 VM OVERVIEW

## 1️⃣ SIEM — WAZUH SERVER

- [ ] VM Name: `soc-wazuh`
- [ ] OS: Ubuntu Server 22.04 LTS
- [ ] CPU: 4 cores
- [ ] RAM: 8 GB
- [ ] Storage: 50–80 GB

### Install:
- [ ] Wazuh Manager
- [ ] Wazuh Dashboard (OpenSearch)
- [ ] Filebeat

### Configure:
- [ ] Agent enrollment (later VMs)
- [ ] Log ingestion
- [ ] Basic alert rules

---

## 2️⃣ NIDS — SURICATA

- [ ] VM Name: `soc-suricata`
- [ ] OS: Ubuntu Server 22.04
- [ ] CPU: 2 cores
- [ ] RAM: 3–4 GB
- [ ] Storage: 20–30 GB

### Install:
- [ ] Suricata

### Configure:
- [ ] Interface monitoring
- [ ] Ruleset (Emerging Threats)
- [ ] Log output (EVE JSON)

---

## 3️⃣ NETWORK ANALYSIS — ZEEK

- [ ] VM Name: `soc-zeek`
- [ ] OS: Ubuntu Server 22.04
- [ ] CPU: 2 cores
- [ ] RAM: 3–4 GB
- [ ] Storage: 20–30 GB

### Install:
- [ ] Zeek

### Configure:
- [ ] Traffic monitoring
- [ ] Log generation

---

## 4️⃣ VULNERABILITY SCANNER — OPENVAS

- [ ] VM Name: `soc-openvas`
- [ ] OS: Kali Linux OR Greenbone Community Edition
- [ ] CPU: 2 cores
- [ ] RAM: 6 GB
- [ ] Storage: 50 GB

### Install:
- [ ] OpenVAS (GVM)

### Configure:
- [ ] Feed update
- [ ] Scan profiles
- [ ] Target (lab VM)

---

## 5️⃣ SOAR — SHUFFLE

- [ ] VM Name: `soc-shuffle`
- [ ] OS: Ubuntu Server 22.04
- [ ] CPU: 2 cores
- [ ] RAM: 2 GB
- [ ] Storage: 20 GB

### Install:
- [ ] Docker
- [ ] Shuffle (via Docker)

### Configure:
- [ ] Basic workflow
- [ ] Webhook trigger

---

## 6️⃣ TARGET SERVER (LOG GENERATION)

- [ ] VM Name: `lab-target`
- [ ] OS: Debian 12 OR Ubuntu Server
- [ ] CPU: 2 cores
- [ ] RAM: 2 GB
- [ ] Storage: 20 GB

### Install:
- [ ] SSH server
- [ ] Apache / Nginx
- [ ] Wazuh Agent

### Use:
- [ ] Generate logs
- [ ] Simulate attacks

---

## 7️⃣ MONITORING STACK

- [ ] VM Name: `soc-monitor`
- [ ] OS: Ubuntu Server 22.04
- [ ] CPU: 2 cores
- [ ] RAM: 4 GB
- [ ] Storage: 30 GB

### Install:
- [ ] Prometheus
- [ ] Grafana
- [ ] Loki

### Configure:
- [ ] Metrics collection
- [ ] Dashboards
- [ ] Log ingestion

---

## 8️⃣ AUTOMATION NODE

- [ ] VM Name: `soc-ansible`
- [ ] OS: Ubuntu Server 22.04
- [ ] CPU: 2 cores
- [ ] RAM: 2 GB
- [ ] Storage: 20 GB

### Install:
- [ ] Ansible
- [ ] Git

### Configure:
- [ ] Inventory (all VMs)
- [ ] Playbooks:
  - [ ] User creation
  - [ ] Package install
  - [ ] Service deployment

---

# 🔗 INTEGRATION TASKS

- [ ] Install Wazuh agent on:
  - [ ] lab-target
  - [ ] soc-suricata
  - [ ] soc-zeek

- [ ] Send Suricata logs → Wazuh
- [ ] Send Zeek logs → Wazuh
- [ ] Connect OpenVAS scan results manually (analysis)

---

# 🧪 TEST SCENARIOS (MANDATORY)

## 🔐 Security Events
- [ ] SSH brute force (hydra)
- [ ] Failed login attempts
- [ ] Suspicious network traffic

## 📊 Monitoring
- [ ] CPU spike detection
- [ ] Service down alert

## ⚙️ Automation
- [ ] Deploy service via Ansible
- [ ] Update systems via playbook

---

# 🎯 PROGRESSION PLAN

## Phase 1 — Base Setup
- [ ] All VMs created
- [ ] OS installed
- [ ] Network working

## Phase 2 — Core SOC
- [ ] Wazuh running
- [ ] Agents connected

## Phase 3 — Detection
- [ ] Suricata + Zeek logs visible
- [ ] Alerts generated

## Phase 4 — Automation
- [ ] Ansible working
- [ ] Basic playbooks running

## Phase 5 — Advanced
- [ ] Shuffle workflows
- [ ] OpenVAS scans
- [ ] Full incident simulation

---

# 🚀 END GOAL

You can:
- [ ] Explain full SOC architecture
- [ ] Show real alert (attack → detection)
- [ ] Demonstrate Ansible automation
- [ ] Troubleshoot issues live

👉 This = **job-ready for Junior Security Engineer**