# System Monitoring Suite

Enterprise-grade Linux monitoring platform for real-time network surveillance, system resource tracking, process anomaly detection, and automated security alerting.

Built for production servers and security-sensitive environments where visibility into every layer of system activity is non-negotiable.

![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![Shell](https://img.shields.io/badge/Shell-Bash_4.0+-4EAA25?logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.6+-3776AB?logo=python&logoColor=white)
![Dashboard](https://img.shields.io/badge/Dashboard-Flask_SocketIO-000000?logo=flask)

## What It Does

Four monitoring modules run continuously as a systemd service, collecting metrics every 30-60 seconds and surfacing anomalies through a live web dashboard and multi-channel alerting.

### Monitoring Modules

| Module | Coverage |
|--------|----------|
| **Network Monitor** | Real-time bandwidth (RX/TX per interface), active TCP/UDP connections, suspicious port detection, packet analysis, DNS activity, ping latency |
| **System Monitor** | Per-core CPU utilization, RAM/swap usage, disk I/O, filesystem health, hardware temperature sensors, load averages |
| **Process Monitor** | Process lifecycle tracking, zombie detection, top CPU/memory consumers, crypto miner detection, reverse shell identification, suspicious process flagging |
| **Log Rotator** | Daily rotation with compression, 7-day retention, structured timestamped format, audit trail preservation |

### Security Detection

| Detection | Method |
|-----------|--------|
| Intrusion attempts | Suspicious network pattern matching |
| Crypto miners | Known mining binary identification (xmrig, minerd, cgminer) |
| Reverse shells | Netcat, socat, and pipe-based shell patterns |
| Brute force | Failed authentication attempt tracking |
| Resource abuse | Threshold-based CPU/memory/disk alerting |
| Anomalous traffic | Unusual connection counts and port activity |

### Alert Thresholds

| Resource | Default Threshold |
|----------|-------------------|
| CPU | > 80% |
| Memory | > 85% |
| Disk | > 90% |
| Bandwidth | > 100 Mbps |

Alerts dispatch via email, Slack webhooks, or custom HTTP endpoints with configurable cooldown periods.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    systemd Service                       │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Network    │  │    System    │  │   Process    │  │
│  │   Monitor    │  │   Monitor    │  │   Monitor    │  │
│  │   (30s)      │  │   (60s)     │  │   (45s)      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
│         │                 │                  │          │
│  ┌──────┴─────────────────┴──────────────────┴───────┐  │
│  │              Structured Log Pipeline               │  │
│  │     Daily rotation · Compression · 7-day retain   │  │
│  └──────────────────────┬────────────────────────────┘  │
│                         │                               │
│  ┌──────────────────────┴────────────────────────────┐  │
│  │              Flask + SocketIO Dashboard            │  │
│  │         Live metrics · Alerts · Log viewer         │  │
│  │              http://localhost:8080                  │  │
│  └────────────────────────────────────────────────────┘  │
│                                                         │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Alert      │  │   Health     │  │   Report      │  │
│  │  Sender     │  │   Daemon     │  │   Generator   │  │
│  │  Email/Slack│  │   (5 min)    │  │   JSON/CSV    │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## Dashboard

Live web interface with real-time SocketIO updates:

- **System overview** — CPU, memory, disk, temperature at a glance
- **Network panel** — Bandwidth graphs, active connections, listening ports
- **Process tracker** — Top consumers, suspicious processes, zombie detection
- **Alert feed** — Real-time notifications with severity levels
- **Log viewer** — Last 100 entries with level filtering
- **Data export** — JSON export for external analysis

## Stack

| Component | Technology |
|-----------|-----------|
| Monitoring | Bash 4.0+ (ss, netstat, iftop, vnstat, tcpdump, sysstat) |
| Dashboard | Flask, Flask-SocketIO, psutil |
| Analysis | Python (pandas, numpy), log-analyzer |
| Alerts | Email, Slack webhooks, custom HTTP |
| Deployment | systemd service with security hardening |
| Platforms | Ubuntu 20.04+, Debian 10+, CentOS 8, Rocky Linux 8, Amazon Linux 2 |

## Security Hardening

The systemd service runs with strict isolation:

- `PrivateTmp=true` — Isolated temporary filesystem
- `ProtectSystem=strict` — Read-only root filesystem
- `NoNewPrivileges=true` — Prevents privilege escalation
- Resource limits: 65,536 open files, 4,096 max processes

## Performance

Designed for minimal footprint on production systems:

| Metric | Impact |
|--------|--------|
| CPU | 2-5% |
| RAM | 50-100 MB |
| Disk | ~10 MB/day (compressed logs) |

---

## Source Availability

This repository contains project documentation only. Source code is proprietary and not publicly available.

## License

Proprietary. All rights reserved.

---

## Need Monitoring & Security for Your Infrastructure?

We design and deploy custom monitoring solutions, intrusion detection systems, and security hardening for Linux servers and cloud infrastructure.

Whether you need real-time threat detection, compliance-ready audit logging, or full-stack security monitoring — we build it.

**Get in touch:** [ordayee.company@gmail.com](mailto:ordayee.company@gmail.com)
