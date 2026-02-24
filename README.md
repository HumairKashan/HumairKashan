# Hi, I'm Humair 👋

[![Blue Team](https://img.shields.io/badge/Blue%20Team-SOC%20Engineering-%230093A7)](#)
[![Core Stack](https://img.shields.io/badge/Core-Rust%20%7C%20Python-orange)](#)
[![Based In](https://img.shields.io/badge/Based%20In-UAE%20%7C%20Abu%20Dhabi-0A66C2)](#)

---

## 🔐 Security Engineering Focus

I design and build modular security tooling that simulates real-world SOC workflows.

From packet capture and anomaly detection to structured alerting and dashboard visualization —  
my projects are built to mirror how production security systems operate.

**Pipeline mindset:**

> Capture → Detect → Enrich → Triage → Alert

Performance-critical components are written in Rust.  
Analytics and visualization layers are built in Python.

---

## 🛡️ SOC Pipeline Architecture

```mermaid
flowchart LR
    A[Network Traffic / PCAP] --> B[NIDS - Detection Engine]
    B --> C[Log Sentinel - Parsing & IoCs]
    C --> D[SOC Dashboard - Triage View]
    D --> E[Slack / Email Alerts]
