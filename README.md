# bds.home.arpa

[![CI](https://github.com/bdossantos/bds.home.arpa/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/bdossantos/bds.home.arpa/actions/workflows/ci.yml)
[![CD](https://github.com/bdossantos/bds.home.arpa/actions/workflows/cd.yml/badge.svg?branch=master)](https://github.com/bdossantos/bds.home.arpa/actions/workflows/cd.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENCE)

🏡 Infrastructure-as-code, self-hosted services, and smart home configuration for my house — powered by [Home Assistant](https://www.home-assistant.io/), Docker Compose, and pfSense Plus.

## Table of Contents

- [Self-Hosted Services](#self-hosted-services)
- [Home Assistant](#home-assistant)
- [Network Topology](#network-topology)
- [Hardware & Network Devices](#hardware--network-devices)
- [Network Address Plan](#network-address-plan)
- [Deployment](#deployment)
- [Development & CI/CD](#development--cicd)
- [Repository Structure](#repository-structure)
- [Documentation](#documentation)
- [License](#license)

## Self-Hosted Services

All containerized workloads run on a **Synology DiskStation DS720+** (`nas.bds.home.arpa` / `10.92.64.3`) via [`docker-compose.yml`](docker-compose.yml). Internal HTTPS access is served by **pfSense HAProxy** (`10.92.64.254:443`) using automated Let's Encrypt wildcard certificates (DNS-01 validation — no WAN HTTP/HTTPS ports are exposed).

| Service | Purpose | Port(s) | Docker Network | Notes |
| --- | --- | --- | --- | --- |
| **Home Assistant** | Smart home automation, Lovelace UI & HomeKit bridge | `8123/tcp`, `21063/tcp`, `5353/udp` | `host` | Custom multi-stage image ([`Dockerfile`](Dockerfile)), `TZ=Europe/Paris` |
| **Prometheus** | Metrics collection & TSDB | `9090/tcp` | `monitoring` (`172.11.0.0/16`) | 360-day retention; scrapes NAS & pfSense ([`prometheus.yml`](etc/prometheus/prometheus.yml)) |
| **Node Exporter** | Synology NAS host metrics | `9100/tcp` | `monitoring` | Paired with `node_exporter` on `router.bds.home.arpa` |
| **Grafana** | Observability dashboards | `3000/tcp` | `monitoring` | Installs Strava datasource & Worldmap plugins |
| **Paperless-ngx** | Document management & OCR | `8000/tcp` | `paperless` (`172.12.0.0/16`) | SQLite (WAL mode) + Redis (`paperless-broker`), Gotenberg (`:3001`), Tika (`:9998`) |
| **Anki** | Self-hosted Anki sync server | `8081/tcp` | `anki` (`172.13.0.0/16`) | Custom image (`bdossantos/anki`) |
| **Radicale** | CalDAV & CardDAV server | `5232/tcp` | `radicale` (`172.14.0.0/16`) | Custom image (`bdossantos/radicale`) |

> Every image in [`docker-compose.yml`](docker-compose.yml) is pinned by both version tag and SHA-256 digest, with `restart: always` and isolated bridge subnets (`172.10.0.0/16`–`172.14.0.0/16`).

## Home Assistant

Configuration lives under [`homeassistant/`](homeassistant/) and runs on a custom hardened Python 3.14 Debian Trixie image defined in [`Dockerfile`](Dockerfile).

- **Modern Lovelace Dashboard**: YAML-mode card-based UI ([`ui-lovelace.yaml`](homeassistant/ui-lovelace.yaml)) organized into 7 mobile-friendly views (*Home*, *Living Room*, *Kitchen*, *Bedroom*, *Hall & Spaces*, *Utilities*, *Scenes & Automation*) with custom light and dark Material Design themes (`modern-home` / `modern-home-dark`). See [Quick Start Guide](docs/QUICK_START.md) and [UI/UX Documentation](docs/UI_IMPROVEMENTS.md).
- **Apple HomeKit Bridge**: Exposes curated lights, switches, motion/temperature/illuminance sensors, living room TV, security camera (H.264 stream copy with audio), people, and 7 scenes (`Good Morning`, `Good Night`, `Movie Time`, `Candle Light`, `Welcome Home`, `Energy Save`, `All Off`) on port `21063`, discoverable over WireGuard via pfSense `mDNS Bridge`. See [HomeKit Setup](docs/HOMEKIT_SETUP.md).
- **Automations** ([`homeassistant/automation/`](homeassistant/automation/)):
  - **Presence & Modes**: Multi-state presence tracking (`Home`, `Just Arrived`, `Just Left`, `Away`, `Extended Away`), automatic vacation mode after 24h away, guest mode, and presence simulation.
  - **Lighting & Routines**: Sun/ambient-light driven lighting, arrival lights, weekday morning routine, and automatic shutdown of lights and media players when everyone leaves.
  - **Energy & Power**: Off-peak hot water cylinder schedule (`22:30–06:30`), APC BE700G UPS status/outage notifications, and Prometheus export for temperature, luminance, and UPS sensors.
  - **Security**: Automatic camera recording toggled by occupancy (with periodic mismatch safeguards), intrusion detection alerts, and iCloud location refresh on hallway motion.

## Network Topology

```
                       ┌───────────────────────┐
                       │  Bouygues Fiber (ISP) │
                       └───────────┬───────────┘
                                   │
                       ┌───────────▼───────────┐
                       │  Bbox Wi-Fi 6/6E/7    │
                       │  (temp: IPv4 DMZ +    │
                       │   IPv6 DHCPv6-PD)     │
                       │  → target: ext. ONT   │
                       └───────────┬───────────┘
                                   │
                       ┌───────────▼───────────┐
                       │     Netgate 6100      │
                       │    (pfSense Plus)     │
                       └───────────┬───────────┘
                                   │
             ┌─────────────────────┼─────────────────────┐
             │                     │                     │
       ┌─────▼─────┐         ┌─────▼─────┐         ┌─────▼─────┐
       │   WAN1    │         │   WAN2    │         │   LAN1    │
       │(Bbox/ONT) │         │ (Backup)  │         │           │
       └───────────┘         └─────┬─────┘         └─────┬─────┘
                                   │                     │
                             ┌─────▼──────┐        ┌─────▼─────┐
                             │  Netgear   │        │  Netgear  │
                             │   LM1200   │        │  GS308P   │
                             │ (4G LTE)   │        │  Switch   │
                             └────────────┘        └─────┬─────┘
                                                         │
                                         ┌───────────────┴───────────────┐
                                         │                               │
                                   ┌─────▼─────┐                   ┌─────▼─────┐
                                   │ Ports 1-2 │                   │  Uplink   │
                                   │ Synology  │                   │  TP-Link  │
                                   │  DS720+   │                   │ Deco BE85 │
                                   │  NAS LAG  │                   │ (AP Mode) │
                                   └───────────┘                   └─────┬─────┘
                                                                         │ (Wi-Fi)
                                                       ┌─────────────────┴─────────────────┐
                                                       │                                   │
                                                 ┌─────▼──────┐                      ┌─────▼──────┐
                                                 │  TP-Link   │                      │  Philips   │
                                                 │ Deco BE65  │                      │ Hue Bridge │
                                                 │ (Mesh Sat) │                      │     v2     │
                                                 └────────────┘                      └────────────┘
```

### Network Components

- **Bouygues Bbox Wi-Fi 6 / 6E / 7 (Temporary)** → **External ONT (Target)**: Terminates the Bouygues fiber connection; temporarily provides IPv4 DMZ + IPv6 DHCPv6-PD to pfSense until replaced by a direct external ONT on VLAN 100. See [Bouygues Fiber with pfSense](docs/BOUYGUES_FIBER_PFSENSE.md).
- **Netgate 6100** (`pfSense Plus` — see [pfSense Plus Setup & Hardening](docs/PFSENSE_SETUP.md) for full firewall, Kea/Unbound/pfBlockerNG, WireGuard VPN, and HAProxy architecture):
  - **WAN1**: Primary Bouygues FTTH uplink (`Tier 1`, dual-stack IPv4 + IPv6 `IA_PD`).
  - **WAN2**: Automatic 4G LTE failover (`Tier 5`) via **Netgear LM1200**.
  - **LAN1**: Internal dual-stack network (`10.92.64.0/22` + tracked IPv6 `/64`) connected to the Netgear switch.
  - **VPN**: WireGuard remote access (`tun_wg0`, `10.92.68.1/24`) with mDNS bridging to `LAN1`.
- **Netgear LM1200** (4G LTE Backup Modem):
  - CAT 4 LTE (up to 150 Mbps down / 50 Mbps up), Nano-SIM slot, 2 × Gigabit Ethernet ports, 2 × TS-9 external antenna connectors, USB-C power.
  - Management UI at `http://192.168.5.1` (`lte.bds.home.arpa`).
  - Connected to pfSense `WAN2` (`DHCP`, `Block bogons` enabled) as **Tier 5** failover in Gateway Group `WAN` (behind `WAN1` FTTH **Tier 1**, trigger `Member Down`, failover state killing enabled).
  - Supports **Router Mode** (default, keeps `192.168.5.1` reachable with `Block private networks` unchecked on `WAN2`) or **Bridge Mode** (IP passthrough eliminating double-NAT; requires a `192.168.5.x` Virtual IP Alias on `WAN2` for WebUI access).
- **Netgear GS308P-100PES Switch**: 8-port Gigabit PoE switch.
  - Ports 1–2: Synology DS720+ NAS (link aggregation for increased bandwidth and redundancy).
  - Uplink: TP-Link Deco BE85 main Wi-Fi mesh node (AP mode).
- **TP-Link Deco BE85 + Deco BE65**: Wi-Fi 7 mesh system operating in AP mode (`BE85` as wired main node, `BE65` as satellite mesh node), serving wireless clients including the **Philips Hue Bridge v2** (connected over Wi-Fi rather than Ethernet).

## Hardware & Network Devices

| Category | Qty | Model / Description |
| --- | --- | --- |
| **Router / Firewall** | 1 | Netgate 6100 (pfSense Plus) |
| **4G LTE Backup Modem** | 1 | Netgear LM1200 |
| **Switch** | 1 | Netgear GS308P-100PES (8-port Gigabit Ethernet, 4 PoE ports) |
| **Wi-Fi Mesh (AP Mode)** | 1 | TP-Link Deco BE85 (main wired node) |
| **Wi-Fi Mesh (Satellite)** | 1 | TP-Link Deco BE65 (mesh satellite) |
| **Wi-Fi Extender** | 1 | Netgear EAX15 |
| **Fiber / Media** | 1 | TP-Link MC220L RJ45 Gigabit Media Converter |
| **Fiber / Media** | 1 | Mini-GBiC SFP Transceiver (Multimode/Monomode, 0.55–10 km) |
| **NAS / Docker Host** | 1 | Synology DiskStation DS720+ |
| **Smart Home Bridge** | 1 | Philips Hue Bridge v2 (Wi-Fi) |
| **UPS** | 1 | APC BE700G-FR Back-UPS ES 700VA / 405W |

## Network Address Plan

Internal IPv4 addressing uses `10.92.64.0/22` (1,022 usable hosts, `10.92.64.1`–`10.92.67.254`) alongside a tracked IPv6 `/64` prefix on `LAN1` and a dedicated WireGuard subnet on `10.92.68.0/24`. Static leases are managed by Kea DHCP and automatically registered in Unbound under `*.bds.home.arpa`.

```
10.92.64.0/22  bds.home.arpa (LAN1)
├── 10.92.64.0/24   infrastructure
│   ├── 10.92.64.1      router.bds.home.arpa         (Netgate 6100 / pfSense Plus)
│   ├── 10.92.64.2      wifi.bds.home.arpa           (TP-Link Deco BE85)
│   ├── 10.92.64.3      nas.bds.home.arpa            (Synology DS720+)
│   ├── 10.92.64.5–.7   wifi-ext.bds.home.arpa       (Wi-Fi mesh satellite / extenders)
│   └── 10.92.64.254    HAProxy Virtual IP           (Internal HTTPS reverse proxy)
├── 10.92.65.0/24   humans (trusted user devices)
│   ├── 10.92.65.1      troubleshootinator.bds.home.arpa
│   └── 10.92.65.2      smartphone.bds.home.arpa
├── 10.92.66.0/24   iot
│   ├── 10.92.66.1      hue.bds.home.arpa
│   ├── 10.92.66.2      phantomii-livingroom.bds.home.arpa
│   ├── 10.92.66.4      smartplug-kitchen.bds.home.arpa
│   ├── 10.92.66.5      hot-water-cylinder.bds.home.arpa
│   ├── 10.92.66.6      nest-protect.bds.home.arpa
│   ├── 10.92.66.7      tv.bds.home.arpa
│   ├── 10.92.66.8      dyson-pure-hot-cool01.bds.home.arpa
│   └── 10.92.66.9      apple-tv.bds.home.arpa
└── 10.92.67.0/24   temporary / guest
    └── 10.92.67.1–.10  Dynamic Kea DHCP pool

10.92.68.0/24  WireGuard VPN (tun_wg0 / opt5)
└── 10.92.68.1          VPN tunnel gateway

Upstream management endpoints (WAN)
├── 192.168.1.254       Bouygues Bbox UI (WAN1, temporary until external ONT)
└── 192.168.5.1         lte.bds.home.arpa (Netgear LM1200 on WAN2)
```

## Deployment

### Prerequisites

Before deploying on the Synology NAS, provision the untracked local secrets and environment files:

- Copy [`homeassistant/secrets.yaml.dist`](homeassistant/secrets.yaml.dist) to `homeassistant/secrets.yaml` and populate your values.
- Ensure host secret/config files exist on `/volume1/docker_datas/`:
  - `/volume1/docker_datas/paperless/.env`
  - `/volume1/docker_datas/anki/.env`
  - `/volume1/docker_datas/radicale/users`

### Deploy on Synology NAS

Run as user `admin` on `nas.bds.home.arpa`:

```sh
git clone https://github.com/bdossantos/bds.home.arpa ~/Code/bds.home.arpa
~/Code/bds.home.arpa/scripts/deploy
```

[`scripts/deploy`](scripts/deploy) pulls the latest repository changes, pulls pinned container images, reconciles the stack with `docker-compose up --remove-orphans -d`, syncs [`etc/prometheus/prometheus.yml`](etc/prometheus/prometheus.yml) to `/volume1/docker_datas/prometheus/`, and updates `~/Code/dockerfiles`.

## Development & CI/CD

### Local Validation

```sh
make install     # Install Python tooling (pre-commit, phue)
make pre-commit  # Run pre-commit hooks across all files
make test        # Run pre-commit, build the Home Assistant image, and run check_config
```

### Automation Pipelines

- **CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml))**: Runs `make install` and `make test` (pre-commit checks + Home Assistant Docker build + `homeassistant --script check_config`) on every push and pull request targeting `master`.
- **CD ([`.github/workflows/cd.yml`](.github/workflows/cd.yml))**: Builds and pushes `bdossantos/home-assistant` (`latest`, `<version>`, and `<version>-<sha>`) to Docker Hub on pushes to `master`.
- **Dependabot ([`.github/dependabot.yml`](.github/dependabot.yml))**: Weekly grouped updates for Docker images, Python dependencies, and GitHub Actions.

## Repository Structure

```
.
├── .github/                  # CI/CD workflows, Dependabot, repo conventions
├── docs/                     # Network, pfSense, HomeKit, UI, and migration guides
├── etc/prometheus/           # Prometheus scrape configuration
├── homeassistant/            # Home Assistant configuration, automations, themes & Lovelace UI
│   ├── automation/           # Presence, lighting, security, power, hot water & vacation rules
│   ├── customize/            # Entity friendly names and icons
│   ├── scene/                # HomeKit-compatible scenes
│   ├── script/               # Morning routine, presence simulation, HomeKit scripts
│   ├── themes/               # Custom Material Design light/dark themes
│   ├── configuration.yaml    # Core Home Assistant & HomeKit configuration
│   └── ui-lovelace.yaml      # YAML-mode Lovelace dashboard
├── scripts/                  # Deployment and helper scripts (deploy, setup-hue, netdata)
├── Dockerfile                # Multi-stage Home Assistant container image
├── docker-compose.yml        # Full NAS service stack
└── Makefile                  # Local install, lint, and test targets
```

## Documentation

| Guide | Description |
| --- | --- |
| [pfSense Plus Setup & Hardening](docs/PFSENSE_SETUP.md) | Netgate 6100 dual-WAN failover, IPv6, Kea/Unbound/pfBlockerNG, HAProxy + ACME, WireGuard VPN, firewall hardening, and Netgate USB flashing |
| [Bouygues Telecom Fiber with pfSense](docs/BOUYGUES_FIBER_PFSENSE.md) | Temporary Bbox IPv4 DMZ + IPv6 DHCPv6-PD setup, troubleshooting, and future external ONT (VLAN 100) migration |
| [HomeKit Integration](docs/HOMEKIT_SETUP.md) | HomeKit bridge settings, exposed entities, scenes, iOS pairing, and debugging |
| [Home Assistant Quick Start](docs/QUICK_START.md) | Walkthrough of Lovelace views, room controls, quick actions, and themes |
| [UI/UX Documentation](docs/UI_IMPROVEMENTS.md) | Lovelace dashboard architecture, custom themes, and entity customization |
| [Paperless-ngx: PostgreSQL to SQLite](docs/PAPERLESS_SQLITE_MIGRATION.md) | Offline export/import migration runbook, SQLite storage requirements, and rollback procedure |

## License

Released under the [MIT License](LICENCE).
