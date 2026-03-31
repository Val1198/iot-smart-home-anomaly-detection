# 🔐 Anomaly Detection in IoT Smart Home Networks

> **MCA Final Year Research Project** — Guru Gobind Singh Indraprastha University, New Delhi
> **Focus:** Cybersecurity vulnerabilities in smart home environments & real-time anomaly detection
> **Tools:** Wireshark · Python · Network Traffic Analysis

---

## 📌 Project Overview

Smart homes are becoming increasingly common — but most IoT devices are deployed with little regard for network security. This project investigates how an attacker could exploit a live smart home network, and how **anomaly detection techniques** can identify suspicious behaviour before serious damage occurs.

Using **live home network traffic** captured with **Wireshark**, this research simulates realistic breach scenarios and proposes a practical, layered mitigation framework for smart home deployments.

---

## ❓ The Problem

IoT devices (smart bulbs, cameras, thermostats, speakers) constantly communicate over home networks. Most:

- Transmit data with **weak or no encryption**
- Use **default or hardcoded credentials**
- Have **no built-in intrusion detection**
- Are rarely updated with security patches

This creates a silent attack surface inside what people assume is a safe environment.

---

## 🎯 Research Objectives

- Capture and analyse live network traffic from a real smart home environment
- Identify patterns that distinguish **normal** device behaviour from **anomalous** behaviour
- Simulate common IoT attack vectors (unauthorised access, unusual data exfiltration, port scanning)
- Develop and evaluate anomaly detection techniques to flag suspicious traffic
- Propose a practical mitigation framework for smart home users and developers

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Wireshark** | Network packet capture and traffic analysis |
| **Python** | Data processing and anomaly detection scripting |
| **Pandas** | Traffic log analysis and pattern identification |
| **Matplotlib** | Visualisation of traffic patterns and anomalies |
| **PCAP analysis** | Deep packet inspection of captured network data |

---

## 🔬 Methodology

1. **CAPTURE** — Record live network traffic using Wireshark on a real home network
2. **FILTER** — Isolate IoT device traffic from general household internet usage
3. **BASELINE** — Establish normal traffic patterns per device (volume, frequency, destinations)
4. **SIMULATE** — Introduce anomalous events — unusual connections, high-volume transfers
5. **DETECT** — Apply statistical anomaly detection to flag deviations from baseline
6. **ANALYSE** — Classify findings, map to known IoT attack vectors
7. **MITIGATE** — Propose layered security recommendations

---

## 🚨 Key Findings

- **Unencrypted traffic** was identified from multiple smart devices, exposing device type, usage patterns, and in some cases credentials
- **Unusual outbound connections** to unexpected IP ranges were detected, consistent with data exfiltration patterns
- **Irregular packet volumes** at atypical hours provided reliable early indicators of anomalous activity
- **Port scanning behaviour** was successfully detected through sudden spikes in connection attempts
- Statistical baseline deviation proved effective as a lightweight, real-time detection approach

---

## 🛡️ Proposed Mitigation Framework

| Layer | Recommendation |
|-------|---------------|
| **Device Level** | Change default credentials; disable unused services; apply firmware updates |
| **Network Level** | Segment IoT devices onto a separate VLAN; use WPA3 encryption |
| **Traffic Level** | Enable real-time traffic monitoring; set alerts for baseline deviations |
| **Communication Level** | Enforce TLS/HTTPS for all device communications |
| **User Level** | Regular audits of connected devices; awareness of data sharing settings |

---

## 📁 Repository Structure

iot-smart-home-anomaly-detection/
│
├── 📄 README.md                   ← You are here
├── 📋 report/
│   └── Valerie_Rukobo_MCA_Project_Report.pdf   ← Full research report
│
├── 🐍 scripts/
│   ├── traffic_parser.py          ← Parse and clean Wireshark export data
│   ├── baseline_builder.py        ← Build normal traffic baseline per device
│   └── anomaly_detector.py        ← Flag deviations from baseline
│
└── 📊 assets/
    └── (screenshots / diagrams)
Prerequisites
pip install pandas matplotlib scapy
Running the anomaly detector
# Step 1: Export your Wireshark capture as CSV
# File → Export Packet Dissections → As CSV

# Step 2: Parse the traffic log
python scripts/traffic_parser.py --input capture.csv --output parsed_traffic.csv

# Step 3: Build a baseline from normal traffic
python scripts/baseline_builder.py --input parsed_traffic.csv

# Step 4: Run anomaly detection
python scripts/anomaly_detector.py --input parsed_traffic.csv --threshold 2.5
