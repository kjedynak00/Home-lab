# 🗄️ Archive

Manifests of apps that are not in use. Nothing here is deployed: no ArgoCD application points at this folder, and Renovate does not scan it, so image versions are out of date.

| App | What it is | Notes |
| :--- | :--- | :--- |
| **BentoPDF** | Self-hosted PDF toolkit | removed from ArgoCD 03.12.2026 |
| **Homepage** | Dashboard / landing page | – |
| **Ollama + Open WebUI** | Local AI stack with web interface | – |
| **qBittorrent** | Torrent client with web UI | – |
| **Syncthing** | Continuous file synchronization | prepared, never deployed |
| **WordPress + MariaDB + phpMyAdmin** | CMS with database stack | – |

## Bringing an app back

1. `git mv archive/<name> apps/<name>`
2. Update the image tags to current, pinned versions and review the manifest.
3. Follow **Add a new app** in the [main README](../README.md#-workflow), and move the app out of the archived rows there.
