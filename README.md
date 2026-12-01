# 🏠 Homelab Setup

Production Kubernetes homelab powered by ArgoCD – YAML manifests for daily apps, monitoring, automation and backups

[![GitHub stars](https://img.shields.io/github/stars/kjedynak00/Home-lab?style=social)](https://github.com/kjedynak00/Home-lab)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-v3.4-green)](https://argo-cd.readthedocs.io)
![Proxmox](https://img.shields.io/badge/Proxmox-VE-orange)
![Kubernetes](https://img.shields.io/badge/k3s-v1.36-blue)
![Longhorn](https://img.shields.io/badge/Longhorn-v1.12-purple)
![Maintenance](https://img.shields.io/badge/Maintained-Yes-brightgreen)


---
## 🚀 Description
Personal homelab infrastructure built with Proxmox + Kubernetes (k3s) + ArgoCD (GitOps approach).  
Includes daily-use applications, monitoring with Beszel, workflow automation with n8n and automated nightly backups to a NAS.

Everything in the cluster comes from this repository: a change is a commit to `main`, and ArgoCD applies it.

---
## 🧱 Stack

| Layer | Tool |
| :--- | :--- |
| **Virtualization** | Proxmox VE |
| **Kubernetes** | k3s v1.36, 2 nodes on Ubuntu 24.04 (control plane on a Proxmox VM + bare-metal worker) |
| **GitOps** | ArgoCD v3.4 – every app is synced from this repository (`main`, self-heal on) |
| **Storage** | Longhorn v1.12 (2 replicas per volume) + Synology NAS over NFS |
| **Ingress** | Traefik (bundled with k3s) |
| **External access** | Cloudflare Tunnel + Cloudflare Access (no open ports on the router) |
| **Monitoring** | Beszel – CPU, RAM, disks, temperatures and S.M.A.R.T. disk health |

---
## 🗺️ How it works

```
                 Internet
                    │
        Cloudflare Access (login)
                    │
            Cloudflare Tunnel
                    │
   ┌────────────────┴─────────────────┐
   │   k3s cluster (namespace default) │
   │   Traefik → Service → Pod         │      GitHub: Home-lab (main)
   │   Longhorn volumes (2 replicas)   │ ◄──── ArgoCD (sync + self-heal)
   └────────────────┬─────────────────┘
                    │ NFS
          Synology NAS (data + backups)
```

---
## ✨ App Dashboard

| Name | What it is doing | Address | Data | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Kavita** | Self-hosted digital library | `kavita.kacperjedynak.pl` | config on Longhorn, books on the NAS | 🟢 Production |
| **Mealie** | Recipe management application | `meal.kacperjedynak.pl` | Longhorn | 🟢 Production |
| **Beszel** | Lightweight monitoring tool with S.M.A.R.T. disk health | `beszel.kacperjedynak.pl` | Longhorn | 🟢 Production |
| **n8n** | Workflow automation / low-code pipelines | `n8n.kacperjedynak.pl` | Postgres + Longhorn | 🟢 Production |
| **Vaultwarden** | Lightweight password manager (Bitwarden server) | `vault.kacperjedynak.pl` | directly on the NAS | 🟢 Production |
| **Roampage** | Dashboard / landing page with health checks and service management | `home.kacperjedynak.pl` | Longhorn | 🟢 Production |
| **Firefly III** | Self-hosted personal finance and budgeting manager | `firefly.kacperjedynak.pl` | Postgres + Longhorn | 🟢 Production |
| **Docmost** | Collaborative wiki and documentation | `docs.kacperjedynak.pl` | Postgres + Redis + Longhorn | 🟢 Production |
| **BentoPDF** | Self-hosted PDF toolkit | `pdf.kacperjedynak.pl` | – | 🟢 Production |
| **File Browser** | Web file manager for files stored on the NAS | `files.kacperjedynak.pl` | files on the NAS, DB on Longhorn | 🟡 Prepared, not deployed yet |
| **Syncthing** | Continuous file synchronization | `sync.kacperjedynak.pl` | config on Longhorn, files on the NAS | 🟡 Prepared, not deployed yet |
| **Adguard** | Network-wide ad and tracker blocking with DNS-level protection | – | Longhorn | ⚪ Inactive |
| **Homepage** | Dashboard / landing page | – | – | ⚪ Inactive |
| **Wordpress + mariadb + phpmyadmin** | CMS with database stack | – | Longhorn | ⚪ Inactive |
| **Ollama + open web UI** | Local AI stack with web interface | – | Longhorn | ⚪ Inactive |
| **qBittorrent** | Torrent client with web UI | – | NAS USB share | ⚪ Inactive |

🟢 runs in the cluster and is managed by ArgoCD · 🟡 manifest ready, no ArgoCD application yet · ⚪ kept in the repo, not running

---
## 🤖 Automation
- **Discord → Firefly III bot (n8n)** – add expenses straight from a Discord channel (`12,50 transport taxi`), with category validation and error replies
- **Bot commands** – `!wyplata` (add salary as income), `!ile` (spending this month), `!ostatnie` (latest transactions), `!kategorie` (available categories), `!cofnij` (undo the last expense added by the bot), `!help`
- **Weekly summary** – every Sunday at 20:00: spending since Monday, daily average, top categories and a comparison with the previous week
- **Monthly summary** – on the 1st of every month: spending per category compared with the previous month, sent to Discord
- **Free games (n8n)** – notifications about free games
- **Heartbeat monitoring** – Beszel pings healthchecks.io, so an outage of the monitoring itself is also noticed
- **Daily report and auto-updates** – shell scripts run by cron on the control-plane node (kept in the separate `bash-scripts` repo)

---
## 💾 Backups
All backups go to the NAS (`home-lab/data/backups/`).

| What | How | When | Retention |
| :--- | :--- | :--- | :--- |
| **Longhorn volumes** (all apps) | Longhorn `RecurringJob` in [`backups/backups.yaml`](backups/backups.yaml) | Daily at 03:00 | 7 backups |
| **Postgres dumps** (Firefly, n8n, Docmost) as `.sql.gz` | `CronJob` in [`backups/backups.yaml`](backups/backups.yaml) | Daily at 03:30 | 14 days |
| **Kubernetes Secrets** (encrypted with `age`) | `secrets-backup.sh` in root cron on the control-plane node | Sundays at 03:00 | 8 backups |

---
## 🔐 Security
- No secrets in this repository – it is public. Passwords and tokens live in Kubernetes Secrets created by hand and are referenced via `secretKeyRef`
- All web apps are published through Cloudflare Tunnel and protected by Cloudflare Access – no ports are open on the router
- HTTPS enforced everywhere
- Vaultwarden runs with sign-ups and invitations disabled
- Secret backups are encrypted with `age` before they reach the NAS

---
## 📂 Repository Structure
```
Home-lab/
├── apps/       # one folder per application (Deployment, Service, Ingress, PVC...)
│   ├── bentopdf/
│   ├── beszel/          # server + agent DaemonSet on every node
│   ├── docmost/
│   ├── file-browser/
│   ├── firefly/
│   ├── kavita/
│   ├── mealie/
│   ├── n8n/
│   ├── roampage/
│   ├── syncthing/
│   ├── vaultwarden/
│   └── ...              # inactive apps: adguard, homepage, ollama, qbittorrent, wordpress-stack
└── backups/    # Longhorn recurring backup + nightly Postgres dumps
```

All apps run in the `default` namespace. The ArgoCD `Application` objects are created in the cluster and point at a folder in this repo (for example `apps/docmost`).

---
## 🔄 Workflow

**Change an app** – edit its YAML → commit → push to `main`. ArgoCD syncs it within a few minutes.

> Don't change ArgoCD-managed resources with `kubectl edit` or `kubectl patch` – self-heal reverts them. Secrets are the only exception: they are created by hand and never stored here.

**Add a new app**
1. Create `apps/<name>/<name>.yaml` (Deployment, Service, Ingress, PVC on `longhorn` or NFS).
2. Create the Secrets it needs with `kubectl` and reference them via `secretKeyRef`.
3. Create an ArgoCD application pointing at `apps/<name>`.
4. Add the hostname to the Cloudflare Tunnel and an Access policy.
5. If it has a Postgres database, add it to the dump job in `backups/backups.yaml`.

**Upgrade an app** – most images use `latest`. Pinned images (for example Docmost `0.95.0`) are upgraded by changing the tag – back up Postgres first.

---
## 🛠️ Infrastructure Specs

| Role | Hardware | Address | Specs |
| :--- | :--- | :--- | :--- |
| **Main Server** | Fujitsu Esprimo Q957 | `192.168.100.10` | Intel i5-7500T, 32 GB RAM – Proxmox VE (NVMe + HDD) |
| **K8s control plane** | VM on the main server | `192.168.100.14` | k3s server + cron jobs with scripts |
| **Worker Node** | Fujitsu Esprimo Q957 | `192.168.100.15` | Intel i5-7500T – bare-metal k3s agent |
| **Storage NAS** | Synology DS213j | `192.168.100.91` | NFS storage for app data and backups |

Beszel monitors both nodes (agent as a DaemonSet) and the Proxmox host (agent as a systemd service).

---
## 📌 Notes
- GitOps managed via ArgoCD
- Modular YAML manifests for easy expansion
- Designed for learning, experimentation, and production-like workloads
- Full documentation and a disaster-recovery guide live in my private Docmost wiki
- New services are continuously being added

---
## 👋 Contact
 - Author: Kacper Jedynak
 - E-mail: [kacperjedynak00@gmail.com](mailto:kacperjedynak00@gmail.com)
 - Linkedin: [My Profile](https://www.linkedin.com/in/kacper-jedynak/)
