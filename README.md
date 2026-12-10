<div align="center">
  <img src="assets/header.svg" width="100%" alt="T13o, Senior Infrastructure Analyst" />
  <br/><br/>
  <a href="https://shop.satrawi.com"><img src="https://img.shields.io/badge/Shop-shop.satrawi.com-33ff66?style=for-the-badge&labelColor=050a06&logo=shopify&logoColor=white" alt="Shop" /></a>
  <a href="https://twitch.tv/totostreamz"><img src="https://img.shields.io/badge/Twitch-totostreamz-9146FF?style=for-the-badge&logo=twitch&logoColor=white" alt="Twitch" /></a>
  <a href="https://discord.gg/CXqpB7gGsB"><img src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord server" /></a>
  <img src="https://komarev.com/ghpvc/?username=TheInfamousToTo&color=33ff66&style=for-the-badge&label=Profile+views" alt="Profile views" />
</div>

<br/>

Hi, I'm **T13o** (short for TheInfamousToTo), an infrastructure engineer and developer who enjoys turning everyday IT problems into useful, self-hosted tools. After hours I run a homelab that has grown into a small datacenter, and most of what I build starts as "I wish this existed for my lab" and ends up as an open-source Docker image.

- 🛠️ **I build:** self-hosted applications, infrastructure utilities and automation tools
- ☸️ **Core tools:** Kubernetes (Talos), Docker, Proxmox, TrueNAS, Python, Go, TypeScript, React and PostgreSQL
- 🤖 **Local AI:** self-hosted LLMs and image generation on my own GPU node
- 🤝 **Open source:** maintaining my projects and sending fixes upstream
- 💬 **Ask me about:** homelabs, deployment workflows, observability and practical IT automation
- 🎮 **Beyond IT:** gaming, streaming, Raspberry Pi projects and community tools

---

## 🛒 Shop

Tech work built by one person and run on my own servers, available at **[shop.satrawi.com](https://shop.satrawi.com)**:

- 🎥 **Stream overlays (T13o)**, with a free demo
- 🤖 **Discord bots**, automation and integrations
- 🏋️ **Gym App** and 🍽️ **Meal App**, plus other hosted apps
- 🖥️ **Managed IT & infrastructure** and custom software development

---

## 🏠 The Lab

Around 90 self-hosted apps, all defined as code in a private infrastructure repo: one manifest and one runbook per app.

| Layer | What runs there |
| --- | --- |
| **Compute** | Proxmox VE cluster with LXC containers and VMs |
| **Orchestration** | Talos Linux Kubernetes (immutable, API-driven, no SSH), Rancher, plus Docker hosts via Portainer |
| **Storage** | TrueNAS SCALE serving persistent volumes over iSCSI/NFS through democratic-csi, with scheduled snapshots and database dumps |
| **Networking** | MetalLB, Traefik reverse proxy, Cloudflare Tunnel, WireGuard / Tailscale, AdGuard / Pi-hole DNS |
| **Data & identity** | CloudNativePG (PostgreSQL), Authentik SSO |
| **Secrets** | SOPS + age for cluster secrets, Infisical with External Secrets Operator, nothing in plaintext in Git |
| **Delivery** | Gitea with mirrors, Renovate dependency PRs, Keel image updates, in-cluster image builds |
| **Observability** | Prometheus, Loki, Grafana, Uptime Kuma, ntfy alerts |
| **Security** | Wazuh SIEM, CrowdSec synced to Cloudflare, Trivy image scanning, Kubernetes network policies, Pod Security admission |
| **AI** | GPU node with Ollama, Open WebUI and ComfyUI |
| **Automation** | n8n workflows, Discord bots, Home Assistant with Zigbee and ESPHome sensors |
| **Media & home** | Plex with the *arr stack, Paperless, Homebox, Karakeep, Obsidian |

---

## 🔥 Current Focus

- **Homelab:** everything on the Talos cluster defined as code, one manifest and runbook per app.
- **PiHoleVault:** multi-instance Pi-hole backup and restore, encrypted off-site backups, backup verification and testing.
- **Gold Tracker:** self-hosted gold/silver portfolio tracking plus stocks and ETFs with broker-aware trading fees.
- **Wazuh Vulnerability Explorer:** turning large volumes of vulnerability findings into actionable, fleet-level views.
- **Stream kit:** an OBS overlay package with themes, a PNGtuber avatar, alerts and in-OBS control panels.
- **DevOps & security:** Docker deployments, CI/CD, observability and upstream dependency/security fixes.

---

## 💻 Tech Stack

<details open>
<summary><b>Show / hide</b></summary>


### 🖥️ Languages

![Python](https://img.shields.io/badge/python-3670A0?style=plastic&logo=python&logoColor=ffdd54)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=plastic&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-3178C6?style=plastic&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/bash-%23121011.svg?style=plastic&logo=gnu-bash&logoColor=white)
![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=plastic&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=plastic&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=plastic&logo=java&logoColor=white)
![C](https://img.shields.io/badge/c-%2300599C.svg?style=plastic&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=plastic&logo=c%2B%2B&logoColor=white)
![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=plastic&logo=c-sharp&logoColor=white)
![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=plastic&logo=php&logoColor=white)

### 🌐 Frameworks & Libraries

![Flask](https://img.shields.io/badge/flask-%23000.svg?style=plastic&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=plastic&logo=fastapi)
![React](https://img.shields.io/badge/React-149ECA?style=plastic&logo=react&logoColor=white)
![.Net](https://img.shields.io/badge/.NET-5C2D91?style=plastic&logo=.net&logoColor=white)

### 🗄️ Databases

![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=plastic&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=plastic&logo=mysql&logoColor=white)
![MicrosoftSQLServer](https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=plastic&logo=microsoft%20sql%20server&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=plastic&logo=mariadb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgresql-%23336791.svg?style=plastic&logo=postgresql&logoColor=white)
![InfluxDB](https://img.shields.io/badge/influxdb-%2300ADEF.svg?style=plastic&logo=influxdb&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=plastic&logo=redis&logoColor=white)

### ☁️ DevOps & Cloud Native

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=plastic&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/docker--compose-%230db7ed.svg?style=plastic&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=plastic&logo=kubernetes&logoColor=white)
![Talos Linux](https://img.shields.io/badge/Talos%20Linux-FF7300?style=plastic&logo=talos&logoColor=white)
![Rancher](https://img.shields.io/badge/Rancher-0075A8?style=plastic&logo=rancher&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-%23041CE5.svg?style=plastic&logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-%23EF7B4D.svg?style=plastic&logo=argo&logoColor=white)
![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=plastic&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=plastic&logo=ansible&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=plastic&logo=amazon-aws&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=plastic&logo=Cloudflare&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=plastic&logo=nginx&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-%2324A1C1.svg?style=plastic&logo=traefik&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=plastic&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=plastic&logo=githubactions&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-34495E?style=plastic&logo=gitea&logoColor=white)
![Renovate](https://img.shields.io/badge/Renovate-1A1F6C?style=plastic&logo=renovatebot&logoColor=white)
![SOPS](https://img.shields.io/badge/SOPS%20%2B%20age-2E3440?style=plastic&logo=gnuprivacyguard&logoColor=white)

### 🖥️ OS, Virtualization & Homelab

![Linux](https://img.shields.io/badge/Linux-FCC624?style=plastic&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=plastic&logo=ubuntu&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=plastic&logo=debian&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-EE7200?style=plastic&logo=proxmox&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=plastic&logo=vmware&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hyper--V-0078D7?style=plastic&logo=windows&logoColor=white)
![XCP-ng](https://img.shields.io/badge/XCP--ng-0066CC?style=plastic&logo=xcp-ng&logoColor=white)
![Nutanix](https://img.shields.io/badge/Nutanix-024DA1?style=plastic&logo=nutanix&logoColor=white)
![TrueNAS](https://img.shields.io/badge/TrueNAS-%2301A3DD.svg?style=plastic&logo=truenas&logoColor=white)
![Portainer](https://img.shields.io/badge/Portainer-%2313BEEC.svg?style=plastic&logo=portainer&logoColor=white)

### 📈 Observability

![Grafana](https://img.shields.io/badge/grafana-F46800?style=plastic&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/prometheus-E6522C?style=plastic&logo=prometheus&logoColor=white)
![Loki](https://img.shields.io/badge/loki-0A0A0A?style=plastic&logo=loki&logoColor=white)
![Uptime Kuma](https://img.shields.io/badge/Uptime%20Kuma-5CDD8B?style=plastic&logo=uptimekuma&logoColor=white)
![Zabbix](https://img.shields.io/badge/zabbix-DC382D?style=plastic&logo=zabbix&logoColor=white)

### 🌐 Networking, Security & IoT

![Pi-hole](https://img.shields.io/badge/Pi--hole-%2396060C.svg?style=plastic&logo=pi-hole&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-%2388171A.svg?style=plastic&logo=wireguard&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-%231e1e1e.svg?style=plastic&logo=tailscale&logoColor=white)
![Cisco](https://img.shields.io/badge/cisco-1BA0D7?style=plastic&logo=cisco&logoColor=white)
![Mikrotik](https://img.shields.io/badge/mikrotik-FF6600?style=plastic&logo=mikrotik&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/-RaspberryPi-C51A4A?style=plastic&logo=Raspberry-Pi)
![Home Assistant](https://img.shields.io/badge/home%20assistant-41BDF5?style=plastic&logo=home-assistant&logoColor=white)
![Zigbee](https://img.shields.io/badge/zigbee-EB0443?style=plastic&logo=zigbee&logoColor=white)
![MQTT](https://img.shields.io/badge/mqtt-660066?style=plastic&logo=mqtt&logoColor=white)
![Authentik](https://img.shields.io/badge/Authentik-FD4B2D?style=plastic&logo=authentik&logoColor=white)
![ESPHome](https://img.shields.io/badge/ESPHome-000000?style=plastic&logo=esphome&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-3595F9?style=plastic&logo=wazuh&logoColor=white)
![CrowdSec](https://img.shields.io/badge/CrowdSec-1F2A44?style=plastic&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=plastic&logo=trivy&logoColor=white)
![Infisical](https://img.shields.io/badge/Infisical-000000?style=plastic&logo=infisical&logoColor=white)

### 🤖 AI & Automation

![Ollama](https://img.shields.io/badge/Ollama-000000?style=plastic&logo=ollama&logoColor=white)
![ComfyUI](https://img.shields.io/badge/ComfyUI-1a1a2e?style=plastic&logo=python&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=plastic&logo=n8n&logoColor=white)
![Discord Bots](https://img.shields.io/badge/Discord%20Bots-5865F2?style=plastic&logo=discord&logoColor=white)
![OBS Studio](https://img.shields.io/badge/OBS%20Studio-302E31?style=plastic&logo=obsstudio&logoColor=white)

</details>


---

## 📊 GitHub Analytics

<div align="center">
  <img height="180" alt="GitHub stats" src="https://github-stats-extended.vercel.app/api?username=TheInfamousToTo&show_icons=true&include_all_commits=true&count_private=true&theme=dark&bg_color=050a06&title_color=33ff66&icon_color=33ff66&text_color=c8f5d2&border_color=0f3a1c" />
  <img height="180" alt="Top languages" src="https://github-stats-extended.vercel.app/api/top-langs/?username=TheInfamousToTo&layout=compact&theme=dark&bg_color=050a06&title_color=33ff66&icon_color=33ff66&text_color=c8f5d2&border_color=0f3a1c" />
</div>
<br />
<div align="center">
  <img alt="GitHub streak" src="https://github-readme-streak-stats.herokuapp.com/?user=TheInfamousToTo&theme=dark&background=050a06&border=0f3a1c&ring=33ff66&fire=33ff66&currStreakLabel=33ff66&sideLabels=c8f5d2&dates=1f9e45&stroke=0f3a1c&currStreakNum=c8f5d2&sideNums=c8f5d2" />
</div>

---

## 🚀 Featured Projects

### ⭐ Established Projects

| Project | What it does | Stack | Highlights |
| --- | --- | --- | --- |
| [**PiHoleVault**](https://github.com/TheInfamousToTo/PiHoleVault) | Self-hosted Pi-hole v6 backup and restore manager | JavaScript, React, Docker | ![Stars](https://img.shields.io/github/stars/TheInfamousToTo/PiHoleVault?style=flat-square) · Multi-instance support · Selective restore · Encrypted off-site backups · v2.1.1 |
| [**plex-suggester**](https://github.com/TheInfamousToTo/plex-suggester) | Find something to watch in Plex, solo or with friends | Python, Flask, Docker | ![Stars](https://img.shields.io/github/stars/TheInfamousToTo/plex-suggester?style=flat-square) · Swipe-to-match · Shared rooms · Watchlist integration |
| [**hub-helper**](https://github.com/TheInfamousToTo/hub-helper) | Manage GitHub and Docker Hub project deployments from a web UI | Python, Flask, Docker | ![Stars](https://img.shields.io/github/stars/TheInfamousToTo/hub-helper?style=flat-square) · OAuth · Version tagging · Global deployment analytics |

### 🆕 Newer Projects

| Project | What it does | Stack | Highlights |
| --- | --- | --- | --- |
| [**gold-tracker**](https://github.com/TheInfamousToTo/gold-tracker) | Self-hosted portfolio tracker for precious metals, stocks, and ETFs | Go, React, PostgreSQL, Docker | Spot-price history · P/L tracking · Broker fee schedules · FX accounting |
| [**Wazuh-Vulnerability-Explorer**](https://github.com/TheInfamousToTo/Wazuh-Vulnerability-Explorer) | Security dashboard for prioritizing Wazuh vulnerability findings across a fleet | Python, Wazuh, OpenSearch | CVE grouping · Fleet reach · Historical trends · Authenticated access |

### 🔧 Automation & Utilities

| Project | What it does | Stack | Highlights |
| --- | --- | --- | --- |
| [**N8N-Approval-Service**](https://github.com/TheInfamousToTo/N8N-Approval-Service) | Human-in-the-loop approval before n8n workflows publish content | TypeScript, React, PostgreSQL | Discord approval buttons · Post dashboard · Callback API |
| [**hoyolab-code-notifier**](https://github.com/TheInfamousToTo/hoyolab-code-notifier) | Monitor HoYoLab redemption codes and notify Discord | Python, Docker | Genshin Impact · Honkai: Star Rail · Zenless Zone Zero · Multi-webhook rules |
| [**file-organizer**](https://github.com/TheInfamousToTo/file-organizer) | Organize desktop files into categories | Python, Windows Batch | Dry-run previews · Automated sorting · File statistics |

### 🖥️ Hardware & IoT

| Project | What it does | Stack | Highlights |
| --- | --- | --- | --- |
| [**PI-HAT-Screen**](https://github.com/TheInfamousToTo/PI-HAT-Screen) | OLED system information display for Raspberry Pi | Python, Raspberry Pi | System metrics · Animated display · Burn-in prevention |

### 📚 Academic & Learning

| Project | Description | Language |
| --- | --- | --- |
| [**M251**](https://github.com/TheInfamousToTo/M251) | Course coding projects and mock exams | Java |
| [**M109**](https://github.com/TheInfamousToTo/M109) | Class materials and exercises | C# |
| [**TM112**](https://github.com/TheInfamousToTo/TM112) | Class materials and exercises | Python |

---

## 🤝 Open Source Contributions

Fixes and features I've sent upstream, mostly to self-hosted and homelab projects I run myself.

### ✅ Merged

| Repository | Contribution |
| --- | --- |
| [**blakeblackshear/frigate**](https://github.com/blakeblackshear/frigate) | Fixed spelling mistakes across the documentation ([#23380](https://github.com/blakeblackshear/frigate/pull/23380)) |
| [**harry0703/MoneyPrinterTurbo**](https://github.com/harry0703/MoneyPrinterTurbo) | Remediated fixable Trivy high/critical findings in the CPU image ([#1729](https://github.com/harry0703/MoneyPrinterTurbo/pull/1729)) |
| [**invoicerr-app/invoicerr**](https://github.com/invoicerr-app/invoicerr) | Security dependency fixes for authentication and documentation ([#841](https://github.com/invoicerr-app/invoicerr/pull/841), [#921](https://github.com/invoicerr-app/invoicerr/pull/921)) |
| [**Dictionarry-Hub/profilarr**](https://github.com/Dictionarry-Hub/profilarr) | Fixed CI image pushes to `ghcr.io` by using the repository owner ([#562](https://github.com/Dictionarry-Hub/profilarr/pull/562)) |
| [**torikushiii/hoyolab-auto**](https://github.com/torikushiii/hoyolab-auto) | File logging and Docker improvements ([#103](https://github.com/torikushiii/hoyolab-auto/pull/103)), discord.js and Node 22 upgrade ([#160](https://github.com/torikushiii/hoyolab-auto/pull/160)), optional self-hosted codes API ([#162](https://github.com/torikushiii/hoyolab-auto/pull/162)) |
| [**Guillaume1868/tailscale_dashboard**](https://github.com/Guillaume1868/tailscale_dashboard) | Dashboard enhancements, UI improvements and CI/CD pipelines ([#2](https://github.com/Guillaume1868/tailscale_dashboard/pull/2)) |

### 🔄 Open & Proposed

| Repository | Contribution |
| --- | --- |
| [**we-promise/sure**](https://github.com/we-promise/sure) | Run AI features on a Claude subscription ([#4844](https://github.com/we-promise/sure/pull/4844)) and predict everyday spending on the Bills overview ([#4845](https://github.com/we-promise/sure/pull/4845)) |
| [**roslovets/SP110E-HASS**](https://github.com/roslovets/SP110E-HASS) | Funding/support section and `FUNDING.yml` ([#11](https://github.com/roslovets/SP110E-HASS/pull/11)) |
| [**YOURLS/YOURLS**](https://github.com/YOURLS/YOURLS) | Dark mode for the admin interface ([#4164](https://github.com/YOURLS/YOURLS/pull/4164)) |
| [**usememos/memos**](https://github.com/usememos/memos) | Pagination for the `ListUsers` API ([#5975](https://github.com/usememos/memos/pull/5975)) |
| [**torikushiii/hoyoverse-api**](https://github.com/torikushiii/hoyoverse-api) | Petit Planet codes and a Crimson Witch scraping fix ([#18](https://github.com/torikushiii/hoyoverse-api/pull/18)) |
| [**Zggis/plex-tvtime**](https://github.com/Zggis/plex-tvtime) | Discord notifications for startup and login events ([#48](https://github.com/Zggis/plex-tvtime/pull/48)) |
| [**awesome-selfhosted**](https://github.com/awesome-selfhosted/awesome-selfhosted-data) · [**awesome-docker**](https://github.com/veggiemonk/awesome-docker) | Listing submissions for plex-suggester, hub-helper and PiHoleVault |

---

## 💰 Support

If you like my work, consider buying me a coffee or supporting me on Ko-fi! ☕

[![BuyMeACoffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/TheInfamousToTo)
[![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/theinfamoustoto)

---