# bds.home.arpa

![CI](https://github.com/bdossantos/bds.home.arpa/workflows/CI/badge.svg?branch=master)

🏡 The source code and issue tracker of my house (powered by [@home-assistant](https://www.home-assistant.io/))

## ✨ Recent Updates

### Modern UI/UX Improvements

- **🎨 Modern Lovelace Dashboard**: Upgraded from legacy groups to modern card-based interface
- **🎭 Custom Themes**: Added light and dark theme variants with consistent Material Design
- **📱 Mobile Optimized**: Responsive layouts for all screen sizes
- **🏠 Room-Based Navigation**: Intuitive organization by living spaces
- **⚡ Quick Actions**: One-touch access to common scenes and controls
- **📊 Enhanced Monitoring**: Better visualization of sensors and system status

See the [UI Improvements Documentation](docs/UI_IMPROVEMENTS.md) for detailed information.

## Installation

```
git clone https://github.com/bdossantos/bds.home.arpa ~/Code/bds.home.arpa
~/Code/bds.home.arpa/scripts/deploy
```

## Paperless-ngx: PostgreSQL to SQLite

Paperless uses SQLite at `/app/data/db.sqlite3`, persisted on the host as
`/volume1/docker_datas/paperless/data/db.sqlite3`. Keep this directory on
local storage (not NFS/SMB) so SQLite locking works correctly.

**Changing the Compose configuration does not migrate existing data.**
Complete the export below with the old PostgreSQL configuration before
deploying this change. Do not upgrade the Paperless image during migration.
Use the same Compose project name throughout.

1. Pause uploads and consumption, let pending tasks finish, and record
   document/user counts for comparison. Save the old Compose configuration
   and `/volume1/docker_datas/paperless/.env` securely for rollback. Stop
   Paperless, leaving PostgreSQL running, then export to a new directory:

   ```sh
   docker compose stop paperless-ngx
   docker compose run --rm --no-deps paperless-ngx \
     python3 /app/manage.py document_exporter /app/export/postgres-to-sqlite
   docker compose stop paperless-db
   ```

   Do not continue if the export fails. Verify the export contains the
   manifest and document files, and copy it to a separate backup location.
   The export contains sensitive documents and user data; restrict access.

2. With both services stopped, back up
   `/volume1/docker_datas/paperless-db/14/data` and the Paperless data and
   media directories. Keep the PostgreSQL data untouched for rollback.
   Move `/volume1/docker_datas/paperless/data` and
   `/volume1/docker_datas/paperless/media` to secure backup locations, then
   recreate both as empty directories writable by UID/GID `65534:65534`
   (the custom image's runtime user). Keep the export directory mounted.
   A full import requires an empty database and empty media directories.

3. Deploy the new Compose configuration. Remove obsolete `PAPERLESS_DBHOST`,
   `PAPERLESS_DBPORT`, `PAPERLESS_DBNAME`, `PAPERLESS_DBUSER`,
   `PAPERLESS_DBPASS`, and `POSTGRES_*` entries from
   `/volume1/docker_datas/paperless/.env`; retain other settings and secrets.
   Remove any `PAPERLESS_DATA_DIR` override so the database stays in the
   mounted `/app/data` directory. Do not start the webserver yet.

4. Import offline. The image entrypoint initializes the SQLite schema
   before running the importer, without starting workers or the webserver:

   ```sh
   docker compose run --rm --no-deps paperless-ngx \
     python3 /app/manage.py document_importer /app/export/postgres-to-sqlite
   docker compose run --rm --no-deps paperless-ngx \
     python3 /app/manage.py document_index reindex
   ```

   If import fails, keep Paperless stopped and preserve the export/backups.
   Before retrying, recreate empty data and media directories again; do not
   import over a partially restored database.

5. After a successful import, start Paperless and its dependencies:

   ```sh
   docker compose up -d paperless-ngx
   ```

   Verify login, document/user counts, tags, permissions, search, downloads,
   and a test upload. Confirm the host `data/db.sqlite3` exists and back it
   up together with media while Paperless is stopped. API tokens are not
   exported; regenerate them and update clients. Resume consumption only
   after verification.

For rollback, stop Paperless, preserve the SQLite data/media separately,
restore the old data/media directories, Compose configuration, and `.env`,
then start the old PostgreSQL and Paperless services. Changes made after
cutover will not exist in PostgreSQL. Retain the old database and backups
until the SQLite deployment has been verified; only then remove the stopped
`paperless-db` container. Do not delete its host data during cutover.

See the upstream [exporter/importer documentation][paperless-backup].

[paperless-backup]: https://docs.paperless-ngx.com/administration/#backup

## Hardware and network devices

- 1 \* APC BE700G-FR Onduleur BACK-UPS ES 700VA / 405 W
- 1 \* TP-Link Deco BE85
- 1 \* TP-Link Deco BE65
- 1 \* Module mini-GBiC SFP Multimode-Monomode/0.55-10km
- 1 \* Netgate 6100
- 1 \* Netgear LM1200 (4G LTE Backup Modem)
- 1 \* Netgear GS308P-100PES Switch Gigabit Ethernet 8 Ports with 4 Ports PoE
- 1 \* Netgear EAX15
- 1 \* Philips Hue Bridge v2 (Wi-Fi)
- 1 \* Synology DiskStation DS720+
- 1 \* TP-Link MC220L RJ45 Gigabit Converter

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

- **Bouygues Bbox Wi-Fi 6 / 6E / 7 (Temporary)** → **External ONT (Target)**: Terminates Bouygues fiber optic connection; temporarily provides IPv4 DMZ + IPv6 DHCPv6-PD to pfSense until replaced by an external ONT
- **Netgate 6100** (pfSense Plus router — see [docs/PFSENSE_SETUP.md](docs/PFSENSE_SETUP.md) for full firewall, DNS, VPN, and HAProxy architecture):
  - **WAN1**: Primary internet connection (temporarily behind Bbox, future direct external ONT)
  - **WAN2**: Automatic 4G LTE failover via **Netgear LM1200**
  - **LAN1**: Single internal network (`10.92.64.0/22` + tracked IPv6 `/64`) connected to Netgear switch
- **Netgear LM1200** (4G LTE Backup Modem):
  - CAT 4 LTE (up to 150 Mbps down / 50 Mbps up), Nano-SIM slot, 2 × Gigabit Ethernet ports, 2 × TS-9 external antenna connectors, USB-C power
  - Management UI at `http://192.168.5.1` (`lte.bds.home.arpa`)
  - Connected to pfSense `WAN2` (`DHCP`, `Block bogons` enabled) as **Tier 5** failover in Gateway Group `WAN` (behind `WAN1` FTTH **Tier 1**, trigger `Member Down`, failover state killing enabled)
  - Supports **Router Mode** (default, keeps `192.168.5.1` reachable with `Block private networks` unchecked on `WAN2`) or **Bridge Mode** (IP passthrough eliminating double-NAT; requires a `192.168.5.x` Virtual IP Alias on `WAN2` if you still want WebUI access)
- **Netgear GS308P-100PES Switch**: 8-port Gigabit PoE switch
  - Ports 1-2: Synology DS720+ NAS (link aggregation for increased bandwidth and redundancy)
  - Uplink: TP-Link Deco BE85 main Wi-Fi mesh node (AP mode)
- **TP-Link Deco BE85 + Deco BE65**: Wi-Fi 7 mesh system operating in AP mode (`BE85` as wired main node, `BE65` as satellite mesh node), serving wireless clients including the **Philips Hue Bridge v2** (connected over Wi-Fi rather than Ethernet)

## Network

```
# $ ipcalc 10.92.64.0/22
# Address:   10.92.64.0           00001010.01011100.010000 00.00000000
# Netmask:   255.255.252.0 = 22   11111111.11111111.111111 00.00000000
# Wildcard:  0.0.3.255            00000000.00000000.000000 11.11111111
# =>
# Network:   10.92.64.0/22        00001010.01011100.010000 00.00000000
# HostMin:   10.92.64.1           00001010.01011100.010000 00.00000001
# HostMax:   10.92.67.254         00001010.01011100.010000 11.11111110
# Broadcast: 10.92.67.255         00001010.01011100.010000 11.11111111
# Hosts/Net: 1022                  Class A, Private Internet

10.92.64.0/22 bds.home.arpa
  10.92.64.0/24 infrastructure
    10.92.64.1 router.bds.home.arpa
    10.92.64.2 wifi.bds.home.arpa
    10.92.64.3 nas.bds.home.arpa
    10.92.64.5 wifi-ext.bds.home.arpa
    10.92.64.6 wifi-ext.bds.home.arpa
    10.92.64.7 wifi-ext.bds.home.arpa
  10.92.65.0/24 humans
    10.92.65.1 troubleshootinator.bds.home.arpa
    10.92.65.2 smartphone.bds.home.arpa
  10.92.66.0/24 IOT
    10.92.66.1 hue.bds.home.arpa
    10.92.66.2 phantomii-livingroom.bds.home.arpa
    10.92.66.4 smartplug-kitchen.bds.home.arpa
    10.92.66.5 hot-water-cylinder.bds.home.arpa
    10.92.66.6 nest-protect.bds.home.arpa
    10.92.66.7 tv.bds.home.arpa
    10.92.66.8 dyson-pure-hot-cool01.bds.home.arpa
    10.92.66.9 apple-tv.bds.home.arpa
  10.92.67.0/24 Guest ?
```

## Bouygues Telecom Fiber with pfSense

### Temporary Setup (Behind Bbox Wi-Fi 6 / 6E / 7)

Until an external ONT is installed, the Bbox (`192.168.1.254`) terminates the fiber and forwards IPv4 via DMZ (`192.168.1.1`) while delegating an IPv6 `/64` prefix to pfSense via DHCPv6-PD.

#### 1. Bbox Configuration (`http://mabbox.bytel.fr` or `http://192.168.1.254`)

- Confirm IPv6 is active on the Bbox dashboard (Bouygues typically assigns a `/60` or `/56`; the Bbox delegates up to three `/64` slots to downstream routers).
- **IPv4 DMZ**: Assign pfSense `WAN1` (`192.168.1.1`) to the Bbox DMZ with the IPv4 firewall disabled.
- **DHCPv6 Server & Prefix Delegation**: Go to **Réglages avancés** → **DHCP • IPv6**:
  - Enable **Annonce du serveur DHCPv6** (**ON** — required so the Bbox DHCPv6 server delegates a `/64` to pfSense `WAN1`).
  - Under **Délégation de préfixe IPv6**, enable **`Auto`** mode (or add a static delegation entry binding prefix slot **`1`** to pfSense's `WAN1` MAC / `192.168.1.1` if return routing fails).
- **IPv6 Firewall**: Go to **Réglages avancés** → **Pare-feu IPv6** and set the security level to **`Faible`** (DMZ is IPv4-only; pfSense acts as the stateful IPv6 firewall).

#### 2. pfSense Configuration (Netgate 6100)

- **Global settings (`System > Advanced > Networking`)**:
  - Check **Allow IPv6**.
  - Use a clean standard **DHCP6 DUID** (default `DUID-LLT` or `DUID-LL`).
  - Check **Do not allow PD/Address release** to keep the delegated `/64` stable across reloads and avoid exhausting the Bbox's 3-slot lease pool.
- **WAN1 (`Interfaces > WAN1`)**:
  - Assigned directly to the untagged physical interface connected to the Bbox.
  - **IPv4 Configuration Type**: `DHCP` (no custom options).
  - **Reserved Networks**: Uncheck **Block private networks and loopback addresses** (`192.168.1.1` is RFC 1918).
  - **IPv6 Configuration Type**: `DHCP6` (**Basic** mode).
  - **DHCPv6 Prefix Delegation size**: `64`.
  - Check **Send IPv6 prefix hint**.
  - Check **Request only an IPv6 prefix** (`IA_PD` only — avoids `NoAddrsAvail` rejections on `IA_NA`).
  - Leave **Do not wait for a RA** unchecked (check only if `dhcp6c` stalls waiting for a Bbox RA).
- **Routing (`System > Routing > Gateways`)**:
  - Pin **Default gateway IPv6** explicitly to **`WAN1_DHCP6`** (prevents dual-WAN `WAN2` LTE ambiguity).
- **LAN1 (`Interfaces > LAN1`)**:
  - **IPv6 Configuration Type**: `Track Interface`.
  - **IPv6 Interface**: `WAN1`.
  - **IPv6 Prefix ID**: `0` *(after saving `LAN1`, re-save and apply **`WAN1`** so pfSense writes `prefix-interface` into `/var/etc/dhcp6c_wan.conf`)*.
- **Router Advertisement (`Services > Router Advertisement > LAN1`)**:
  - **Router Mode**: `Unmanaged` (SLAAC).
  - Check **Provide DNS Configuration via the RA Daemon** and leave DNS servers blank so `radvd` advertises pfSense's `LAN1` IPv6 address (Unbound) via RDNSS and `bds.home.arpa` via DNSSL.
- **Firewall (`Firewall > Rules`)**:
  - **`LAN1`**: Use a strict dual-stack (`IPv4+IPv6`) egress allowlist (`Source = LAN1 subnets`, `Gateway = Default`) with IoT WAN-block rules at the top and explicit router `(self)` protection — avoid a catch-all `IPv6 * allow-any` rule. See [docs/PFSENSE_SETUP.md](docs/PFSENSE_SETUP.md) for the full pfSense setup, firewall architecture, and IoT IPv6 containment guide.
  - **`WAN1`**: Keep default deny-inbound active with `Block bogon networks` enabled (pfSense automatically passes link-local DHCPv6 UDP `546`/`547` and required ICMPv6 Neighbor Discovery). Only ICMPv4/ICMPv6 `echoreq` and WireGuard UDP `51820` (`IPv4+IPv6`) are permitted inbound.

#### Troubleshooting Notes (Bbox)

- **`LAN1` has no global IPv6 address & `radvd` is not listed in `Status > Services`**: Inspect `/var/etc/dhcp6c_wan.conf`; if `prefix-interface` is missing inside `id-assoc pd 0`, confirm `LAN1` `IPv6 Prefix ID` is `0`, save `LAN1`, then re-save/apply `WAN1`.
- **`NoAddrsAvail` in `dhcp6c` logs**: Ensure **Request only an IPv6 prefix** is checked on `WAN1`.
- **`NoPrefixAvail` in `dhcp6c` logs**: The Bbox's 3-slot `/64` delegation pool is full from repeated retries/DUID changes — reboot the Bbox.
- **LAN1 gets a global IPv6 address, pings leave `WAN1`, but no replies return**: Confirm Bbox **Pare-feu IPv6** is `Faible`, then reboot the Bbox or bind prefix slot `1` statically to pfSense in the Bbox UI so the Bbox installs the return route to pfSense's `fe80::` link-local address.

### Future Migration (Direct External ONT — Decommissioning the Bbox)

#### 1. Obtaining an External ONT from Bouygues

- Request an external ONT via **Bouygues support chat** (client portal / app).
- The optical SFP transceiver inside a Bbox Wi-Fi 6 / 6E / 7 is passive and cannot be moved into pfSense.
- Match the ONT to your line technology: **XGS-PON / Débit+** uses the 10G **Nokia XS-010X-Q** ONT; **GPON** lines use a GPON ONT.

#### 2. pfSense Cutover Settings (`WAN1`)

- **VLAN (`Interfaces > Assignments > VLANs`)**:
  - Parent Interface: physical `WAN1` NIC.
  - **VLAN Tag**: `100` (Description: `Bouygues Internet`).
  - **VLAN Priority (CoS)**: `0` (set to `6` for DHCP if required by your local NRO).
- **Interface Assignment (`Interfaces > WAN1`)**:
  - Reassign `WAN1` to the `VLAN 100` interface.
  - **MAC Address**: Clone the physical **Bbox MAC address** (printed on the Bbox label).
  - **Reserved Networks**: Re-check **Block private networks and loopback addresses**.
  - **IPv4 Configuration Type**: `DHCP` → Advanced **Send options**: `dhcp-class-identifier "BYGTELIAD"` (DHCP Option 60).
  - **IPv6 Configuration Type**: `DHCP6` → **DHCPv6 Prefix Delegation size**: `60` (or `56` depending on line), check **Send IPv6 prefix hint** and **Request only an IPv6 prefix**.
- **DUID (`System > Advanced > Networking`)**:
  - Set **DHCP6 DUID** to **`DUID-LL`** using the **Bbox MAC address**.
- **`LAN1` & Router Advertisements**: No changes required (`Track Interface` → `WAN1`, Prefix ID `0` continues working automatically, and additional VLANs can track Prefix IDs `1`–`F` once receiving `/60` or `/56`).

## Flash Netgate

```
login admin
sudo diskutil unmountDisk /dev/rdisk4
sudo dd if=/path/to/pfSense-plus-memstick-serial-23.05.1-RELEASE-amd64.img of=/dev/rdisk4 bs=4m status=progress
sudo diskutil eject /dev/rdisk4
```
