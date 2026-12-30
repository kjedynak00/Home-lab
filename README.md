# 🏠 Homelab Setup

Production Kubernetes homelab powered by ArgoCD – YAML manifests for daily apps, monitoring, automation and backups

[![GitHub stars](https://img.shields.io/github/stars/kjedynak00/Home-lab?style=social)](https://github.com/kjedynak00/Home-lab)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-v3.4-green)](https://argo-cd.readthedocs.io)
![Proxmox](https://img.shields.io/badge/Proxmox-VE-orange)
![Kubernetes](https://img.shields.io/badge/k3s-v1.36-blue)
![Longhorn](https://img.shields.io/badge/Longhorn-v1.12-purple)
![Renovate](https://img.shields.io/badge/Renovate-enabled-1A1F6C?logo=renovatebot)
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
| **Updates** | Renovate – pinned image tags, update PRs opened automatically ([`renovate.json`](renovate.json)) |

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

| Name | What it is doing | Data | Status |
| :--- | :--- | :--- | :--- |
| **Kavita** | Self-hosted digital library | config on Longhorn, books on the NAS | 🟢 Production |
| **Mealie** | Recipe management application | Longhorn | 🟢 Production |
| **Beszel** | Lightweight monitoring tool with S.M.A.R.T. disk health | Longhorn | 🟢 Production |
| **n8n** | Workflow automation / low-code pipelines | Postgres + Longhorn | 🟢 Production |
| **Vaultwarden** | Lightweight password manager (Bitwarden server) | directly on the NAS | 🟢 Production |
| **Roampage** | Dashboard / landing page with health checks and service management | Longhorn | 🟢 Production |
| **Firefly III** | Self-hosted personal finance and budgeting manager | Postgres + Longhorn | 🟢 Production |
| **Docmost** | Collaborative wiki and documentation | Postgres + Redis + Longhorn | 🟢 Production |
| **File Browser** | Web file manager for files stored on the NAS | files on the NAS, DB on Longhorn | 🟡 Prepared, not deployed yet |
| **Syncthing** | Continuous file synchronization | config on Longhorn, files on the NAS | ⚪ Archived, never deployed |
| **Homepage** | Dashboard / landing page | – | ⚪ Archived |
| **Wordpress + mariadb + phpmyadmin** | CMS with database stack | Longhorn | ⚪ Archived |
| **Ollama + open web UI** | Local AI stack with web interface | Longhorn | ⚪ Archived |
| **qBittorrent** | Torrent client with web UI | NAS USB share | ⚪ Archived |
| **BentoPDF** | Self-hosted PDF toolkit | – | ⚪ Archived (removed from ArgoCD 03.12.2026) |

🟢 runs in the cluster and is managed by ArgoCD · 🟡 manifest ready, no ArgoCD application yet · ⚪ not running, manifest kept in [`archive/`](archive/)

---
## 🤖 Automation
- **Discord → Firefly III bot (n8n)** – add expenses straight from a Discord channel (`12,50 transport taxi`), with category validation and error replies
- **Bot commands** – `!wyplata` (add salary as income), `!ile` (spending this month), `!ostatnie` (latest transactions), `!kategorie` (available categories), `!cofnij` (undo the last expense added by the bot), `!help`
- **Weekly summary** – every Sunday at 20:00: spending since Monday, daily average, top categories and a comparison with the previous week
- **Monthly summary** – on the 1st of every month: spending per category compared with the previous month, sent to Discord
- **Free games (n8n)** – notifications about free games
- **Heartbeat monitoring** – Beszel pings healthchecks.io, so an outage of the monitoring itself is also noticed
- **Image updates (Renovate)** – a bot scans the manifests and opens a pull request for every new image version; the [Dependency Dashboard](https://github.com/kjedynak00/Home-lab/issues/3) issue lists everything it tracks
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
│   ├── beszel/          # server + agent DaemonSet on every node
│   ├── docmost/
│   ├── file-browser/
│   ├── firefly/
│   ├── kavita/
│   ├── mealie/
│   ├── n8n/
│   ├── roampage/
│   └── vaultwarden/
├── archive/    # unused apps, not deployed and not updated: bentopdf, homepage, ollama, qbittorrent, syncthing, wordpress-stack
├── backups/    # Longhorn recurring backup + nightly Postgres dumps
└── renovate.json  # Renovate config: which files to scan, version rules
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

**Upgrade an app** – every active app uses a pinned image tag (no `latest`). Upgrades come from [Renovate](https://docs.renovatebot.com/):
1. Renovate opens a PR with the new tag and the release notes.
2. Read the notes, merge the PR – ArgoCD rolls it out.
3. Apps with Postgres (Firefly, n8n, Docmost): make sure there is a fresh dump first. Rollback = revert the PR.

Major Postgres/Redis upgrades are disabled in Renovate – they need a dump/restore and are done by hand. Renovate scans only `apps/` and `backups/`, so archived apps are ignored.

---
## 🛠️ Infrastructure Specs

| Role | Hardware | Specs |
| :--- | :--- | :--- |
| **Main Server** | Fujitsu Esprimo Q957 | Intel i5-7500T, 32 GB RAM – Proxmox VE (NVMe + HDD) |
| **K8s control plane** | VM on the main server | k3s server + cron jobs with scripts |
| **Worker Node** | Fujitsu Esprimo Q957 | Intel i5-7500T – bare-metal k3s agent |
| **Storage NAS** | Synology DS213j | NFS storage for app data and backups |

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
 - Website: [kacperjedynak.pl](https://kacperjedynak.pl)
 - E-mail: [kacperjedynak00@gmail.com](mailto:kacperjedynak00@gmail.com)
 - Linkedin: [My Profile](https://www.linkedin.com/in/kacper-jedynak/)
