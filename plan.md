
# 🛡️ Junior Security Engineer (SOC) — Summary & Homelab Checklist

---

# 🎯 ROLE SUMMARY (WHAT YOU MUST BE ABLE TO DO)

A Junior Security Engineer in a SOC environment is responsible for:

- Operating and maintaining Linux-based infrastructure (RHEL / Debian)
- Monitoring systems and analyzing logs
- Detecting and responding to security events
- Automating repetitive tasks (Ansible, scripting)
- Supporting SOC tools (SIEM, SOAR, NIDS, Vulnerability scanners)
- Troubleshooting issues across systems, networks, and services
- Documenting systems, processes, and incidents

---

# 🧠 CORE SKILLS CHECKLIST

## 🐧 Linux & System Administration
- [ ] Install and manage RHEL / Debian systems
- [ ] Systemd services, logs (`journalctl`)
- [ ] User / permission management
- [ ] Package management (apt / dnf)
- [ ] Networking basics (IP, DNS, ports)

---

## 🌐 Networking
- [ ] VLAN, routing, NAT basics
- [ ] Firewall rules (allow/deny traffic)
- [ ] TCP/UDP understanding
- [ ] Packet flow basics

---

## 🔍 SOC / SECURITY
- [ ] Understand SIEM (log aggregation + correlation)
- [ ] Understand NIDS (network traffic inspection)
- [ ] Understand SOAR (automation / response)
- [ ] Basic vulnerability scanning
- [ ] Detect simple attacks (e.g. SSH brute force)

---

## ⚙️ Automation & Scripting
- [ ] Ansible basics (inventory, playbooks, tasks)
- [ ] Shell scripting (bash)
- [ ] Python basics (optional but useful)

---

## 📊 Monitoring & Logging
- [ ] Metrics vs logs vs alerts
- [ ] Prometheus basics
- [ ] Log analysis (Loki / SIEM)

---

## 🔧 Troubleshooting
- [ ] Read logs → identify issue
- [ ] Debug services / ports
- [ ] Analyze system + network problems

---

# 🧪 HOMELAB ARCHITECTURE (RECOMMENDED)

👉 Each SOC component runs on a **separate VM**

## 🖥️ Host Requirements (Minimum)
- CPU: 6–8 cores
- RAM: 24–32 GB
- Storage: 200+ GB SSD

---

# 🧱 VM SETUP OVERVIEW

| VM | Purpose | OS | RAM | CPU | Notes |
|----|--------|----|-----|-----|------|
| 1 | Wazuh (SIEM) | Ubuntu 22.04 | 6–8 GB | 2–4 | Core SOC |
| 2 | Suricata | Ubuntu 22.04 | 2–4 GB | 2 | Network IDS |
| 3 | Zeek | Ubuntu 22.04 | 2–4 GB | 2 | Traffic analysis |
| 4 | OpenVAS | Kali / Greenbone OS | 4–6 GB | 2 | Vulnerability scanner |
| 5 | Shuffle | Ubuntu 22.04 | 2 GB | 1–2 | SOAR automation |
| 6 | Target Server | Debian / RHEL | 2 GB | 1–2 | Generate logs/attacks |
| 7 | Monitoring | Ubuntu 22.04 | 2–4 GB | 1–2 | Prometheus + Grafana |

---

# 📦 SOFTWARE & DOWNLOAD LINKS

## 🧠 SIEM — Wazuh
- https://wazuh.com/install/
- https://documentation.wazuh.com/current/installation-guide/index.html

---

## 🚨 NIDS — Suricata
- https://suricata.io/download/

---

## 🔬 Network Analysis — Zeek
- https://zeek.org/get-zeek/

---

## 🛡️ Vulnerability Scanner — OpenVAS (Greenbone)
- https://greenbone.github.io/docs/latest/
- https://www.kali.org/tools/gvm/

---

## 🔁 SOAR — Shuffle
- https://shuffler.io/docs/install

---

## ⚙️ Automation — Ansible
- https://docs.ansible.com/ansible/latest/installation_guide/index.html

---

## 📊 Monitoring
### Prometheus
- https://prometheus.io/download/

### Grafana
- https://grafana.com/grafana/download

### Loki
- https://grafana.com/oss/loki/

---

# 🧪 PRACTICAL LAB TASKS (MUST DO)

## 🔐 SOC Use Cases
- [ ] Simulate SSH brute force → detect in Wazuh
- [ ] Trigger alert → analyze logs
- [ ] Correlate events in SIEM

---

## 🌐 Network Monitoring
- [ ] Capture traffic with Suricata
- [ ] Analyze logs in Zeek

---

## 🛠️ Automation
- [ ] Create Ansible playbook:
  - install packages
  - create user
  - deploy service

---

## 📊 Monitoring
- [ ] Monitor CPU / RAM in Grafana
- [ ] Send logs to Loki

---

## 🧪 Vulnerability Scan
- [ ] Scan target VM with OpenVAS
- [ ] Identify vulnerabilities

---

# 🎯 FINAL GOAL

You should be able to explain:

- How logs flow into SIEM
- How an alert is generated
- How you investigate an incident
- How you automate a task with Ansible
- How systems are monitored and maintained

---

# 🔥 MINIMUM INTERVIEW READY STACK

If limited time, focus on:

- Wazuh (SIEM)
- Ansible (automation)
- Linux (core)
- Basic networking
- 1 real attack scenario

---

# 🚀 RESULT

If you can:
- run this lab
- explain each component
- show 1–2 real use cases

👉 You are **fully ready for Junior SOC role (ACP level)**
