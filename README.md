# Hi, I'm Humair 👋

[Blue Team] [Security & Systems Engineering] [Core: Rust | Python] [Based in Pakistan | Islamabad]

---

## 🔐 Security Engineering Focus

I design and build modular security tooling, working close to the system: packet capture, log analysis and Linux runtime monitoring, all the way through to structured alerting and dashboard visualization.

My projects are built to mirror how production security systems operate, and I'm aiming at security and systems engineering roles, with solutions architecture as the long-term path.

**Pipeline mindset**

Capture → Detect → Enrich → Triage → Alert

Performance-critical and systems-level components are written in Rust.  
Analytics and visualization layers are built in Python.

---

## 🌐 SOC Pipeline Architecture

Network Traffic / PCAP → Carin – Detection Engine → Sieve – Parsing & IoCs →  
SOC Dashboard – Triage View → Slack / Email Alerts

Aegis extends the same approach to the host, watching runtime behaviour on Linux servers.

---

## 🛡️ Active Security Projects

- **Carin** (Rust, formerly NIDS-V2)  
  Network intrusion detection system. Captures live traffic or PCAP files, extracts flow features,  
  and flags suspicious activity (brute-force, scans, possible C2). Builds on my final-year NIDS project:  
  a Rust packet sniffer feeding 38 traffic features into an unsupervised ensemble (Isolation Forest, LOF, One-Class SVM),  
  benchmarked on UNSW-NB15, with results stored in MongoDB.

- **Sieve** (Rust, formerly Log Sentinel)  
  High-performance log analysis and monitoring tool for Linux/Windows logs. Parses structured events,  
  applies pattern-matching rules, tags findings with MITRE ATT&CK, extracts IoCs,  
  and forwards structured alerts into the SOC pipeline.

- **Aegis** (Rust, eBPF, formerly "eBPF runtime security", early stage)  
  Lightweight Linux runtime security agent built on eBPF with the `aya` crate. Watches what processes actually do  
  (programs started, files touched, network connections, privilege changes) and flags attacks as they happen,  
  using a YAML rules engine and alerts to a SIEM. Goal: a lower-overhead, memory-safe single binary.

- **SOC Dashboard** (Python)  
  A Python-powered dashboard that aggregates alerts from Carin and Sieve,  
  providing a triage view for analysts (timelines, severities, and incident drill-downs).

- **Watchtower** (Rust, WIP)  
  Threat-intel-aware service that pulls IoCs from external feeds and updates detection rules  
  used by Carin and Sieve.

- **Stint** (Rust library, formerly timekit)  
  Zero-dependency crate for parsing and formatting human-friendly durations (`1h 30m`, `2d4h`)  
  to and from `std::time::Duration`. Fully unit-tested and shared across my security tools.

---

## 🎓 Certifications

- IBM Cybersecurity Professional Certificate
- Google Cybersecurity Certificate
- ISC2 Certified in Cybersecurity (CC)
- Cisco SOC Analyst

---

## 📚 Currently Learning

- Linux internals and eBPF for host-level detection
- Elastic / SIEM concepts and detection engineering to complement my custom Rust/Python tooling
- Threat hunting and incident response processes aligned with MITRE ATT&CK

---

## 🎯 Future Goals

- Deploy my full toolchain (Carin, Sieve, Aegis) as a small home-lab "blue team" environment
- Contribute to open-source security / automation projects
- Move into a full-time security / systems engineering role in cyber (open to SOC analyst roles too), and grow into a solutions architect

---

## 📫 Contact

- LinkedIn: [linkedin.com/in/humair-kashan-b8b257261](https://www.linkedin.com/in/humair-kashan-b8b257261)  
- GitHub: [github.com/HumairKashan](https://github.com/HumairKashan)
