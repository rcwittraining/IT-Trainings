# ClearDesk Cloud — Enterprise DaaS Control Plane Simulator (User Guide)

**Publisher:** RCW IT Training (`www.rcwittraining.in`)  
**Format:** 100% offline static HTML/CSS/JS (zero external CDNs, APIs, logins, or telemetry)  
**Synthetic Tenant:** `rcw-lab.example` (`rcwlab7842`)  
**Duration:** ~20–30 minutes · **Score:** 100 points across 7 beginner objectives

> **Trademark & Independence Notice:** ClearDesk Cloud is an independent, unofficial educational simulation lab built for RCW IT Training. All branding, SVG icons, names, synthetic users, and RFC 5737 documentation IP addresses (`192.0.2.x`, `198.51.100.x`) are original and fabricated. Commercial DaaS/VDI trademarks belong solely to their respective owners; this lab is not affiliated with, sponsored by, or endorsed by any vendor.

---

## Architecture Overview

Modern cloud-managed DaaS platforms split infrastructure into two layers:

1. **Cloud Control Plane (Vendor-Managed)** — Hosts the admin console, session broker, licensing, audit log, and edge gateway coordination.
2. **Resource Location (Customer-Managed)** — Hosts Active Directory (`rcw-lab.example`), outbound **Site Bridge Agents**, workload VMs, and profile shares.

Communication from the Resource Location to the Control Plane is **outbound-only HTTPS (TCP 443)** via Site Bridge Agents (deploy 2+ agents per site for High Availability).

---

## The 7 Guided Lab Objectives (100 Points)

| # | Objective | Points | Key Action |
|---|---|---|---|
| 1 | Inspect Tenant Licensing | 10 | Open **Governance → Licensing** to inspect seat usage |
| 2 | Create a Resource Location | 15 | **Infrastructure → Resource Locations → + Add Resource Location** (e.g., `RL-Chennai-Prod`) |
| 3 | Install a Site Bridge Agent | 15 | Click **+ Add Bridge Agent** on your new location (tip: add 2 for HA Pair) |
| 4 | Connect Identity & MFA | 15 | **Infrastructure → Identity & Auth** → switch to **AD + MFA Token** and save |
| 5 | Create a Workload Catalog | 15 | **Hosted Apps & Desktops → Workload Catalogs → + Create Workload Catalog** |
| 6 | Create Access Group & Publish App | 15 | **Hosted Apps & Desktops → Access Groups → + Create Access Group** (assign AD group + Desktop/App) |
| 7 | Launch Session & Audit | 15 | **User App Portal** → launch resource → inspect **Session Monitor** & **System Audit Log** |

---

## Vendor-Neutral Terminology

- **Resource Location:** A datacenter, branch site, or cloud VNet hosting your VMs and directory.
- **Site Bridge Agent:** Lightweight outbound TLS 443 connector linking a Resource Location to the Cloud Control Plane.
- **Workload Catalog:** Pool of identical VMs created from a master image snapshot (supports single-image updates).
- **Access Group:** Maps a Workload Catalog to AD user groups and controls which apps/desktops are published.
- **Edge Access Gateway:** Managed proxy providing secure remote access without exposing inbound firewall ports.
- **Session Monitor:** Live helpdesk view for active sessions, RTT latency, log-on breakdown, and support actions.

---

## Local Privacy & Reset

- All progress is saved in your browser's `localStorage` under `cleardesk_cloud_lab_v1`.
- Zero learner data leaves the browser.
- Export completion proof anytime from **Lab Scorecard → Export JSON Report** or **Print Scorecard**.
- Click **Reset Lab** in the Guided Lab panel or Scorecard to restore the default environment.
