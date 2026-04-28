# 🌐 Home Lab — Network Topology Summary

> Status: Draft — decisions pending / to be revisited

---

## 🏗️ Physical Infrastructure

| Device | Role | Location |
|---|---|---|
| Mikrotik Router | Main internet gateway | Upstairs (remote) |
| Netgear GS308E | Main managed switch, all hosts connected | Local rack |
| Proxmox Server | SOC lab host (all SOC VMs) | Local rack |
| dellc (Precision 7720) | Daily driver — reserved for k3s/k8s lab | Desk |
| dellb (Precision M6800) | Mini streaming server — reserved for k3s/k8s lab | Desk |
| PA-220 Firewall | Planned isolated lab segment (no license) | To be wired |

---

## 🔌 Current Physical Topology

```
[Internet]
    │
[Mikrotik Router]  ← upstairs, ~20m away
    │
[Netgear GS308E — 8 Port Managed Switch]
    ├── Proxmox Server  (SOC lab)
    ├── dellc           (k3s/k8s — future)
    ├── dellb           (k3s/k8s — future)
    └── ...
```

---

## 🖥️ Proxmox Server — Key Detail

- Hosts **all SOC VMs** (Wazuh, Suricata, Zeek, OpenVAS, Shuffle, etc.)
- Has **two NICs**:
  - **NIC 1** (main): management + VM traffic → connected to GS308E, IP in `192.168.10.0/24`
  - **NIC 2** (USB-C): dedicated capture interface → used by Suricata VM for promiscuous/mirrored traffic

---

## 📡 Suricata Capture Strategy

The **Netgear GS308E supports port mirroring**. No 20m cable to Mikrotik needed.

```
GS308E — Port Mirror config:
  Source ports:  all active ports (or selected)
  Destination:   port connected to Proxmox USB-C NIC

Proxmox USB-C NIC (no IP, promiscuous mode)
    │
    └── passed through to soc-suricata VM as capture interface
             │
         Suricata listens here → sees all mirrored switch traffic
```

**Decision required:** ✅ Use Proxmox USB-C NIC (already available — no extra hardware needed)

---

## 🔥 PA-220 — Future Isolated Lab Network

The Palo Alto PA-220 (no license) will be used to create an **isolated lab segment** for attack simulations and vulnerable targets. Basic routing/NAT/firewall rules work without license.

### Planned Future Topology

```
[Internet]
    │
[Mikrotik]  — 192.168.10.0/24  (main network)
    │
[GS308E]
    ├── Port 1:  Proxmox Server NIC 1   (SOC VMs — mgmt)
    ├── Port 2:  Proxmox Server NIC 2   (USB-C — Suricata mirror capture)
    ├── Port 3:  dellc                  (k3s/k8s lab)
    ├── Port 4:  dellb                  (k3s/k8s lab)
    ├── Port 5:  PA-220 WAN             (lab uplink)
    ├── Port 6:  [free]
    ├── Port 7:  Mirror destination     (→ Proxmox USB-C NIC)
    └── Port 8:  [free / mgmt]

[PA-220 Firewall]
    ├── WAN  →  GS308E Port 5
    └── LAN  →  192.168.20.0/24  (isolated lab network)
                    ├── lab-target VM (attacks / log generation)
                    ├── vulnerable VMs
                    └── any future isolated lab devices
```

---

## 🧩 Multi-Lab Integration (Future Goal)

All three lab environments should eventually interconnect:

| Lab | Host | Subnet (planned) | Status |
|---|---|---|---|
| SOC Lab | Proxmox | 192.168.10.x / isolated via PA-220 | 🔨 In progress |
| k3s/k8s Lab | dellc + dellb | TBD | ⏳ Planned |
| Isolated Attack Lab | Behind PA-220 | 192.168.20.0/24 | ⏳ Planned |

Integration approach (to be defined later):
- Routing between segments via Mikrotik or PA-220
- Suricata mirror scope can be extended to cover k3s traffic
- Wazuh agents can run inside k8s nodes for unified log view

---

## ✅ Immediate Decisions Made

- [x] Suricata capture NIC = Proxmox USB-C NIC (no extra hardware needed)
- [x] Port mirroring on GS308E (no cable to Mikrotik required)
- [x] PA-220 will be wired but configured later

## ⏳ Decisions Pending

- [ ] Finalize port assignment on GS308E (which ports to mirror)
- [ ] Confirm lab subnet (192.168.20.0/24?)
- [ ] Define interconnect strategy between SOC lab + k3s/k8s lab
- [ ] PA-220 configuration (policies, NAT, zones)
