# pfSense Plus Setup & Hardening Guide

Public-safe documentation of the **Netgate 6100** (`pfSense Plus`) router configuration, dual-WAN failover, dual-stack IPv6 networking, DNS filtering, internal TLS reverse proxy, WireGuard VPN, and hardened firewall architecture.

> All public IP addresses, ISP prefixes, MAC addresses, private keys, certificates, public domain names, and sensitive host details are intentionally omitted or replaced with placeholders (`<domain>`, `<WAN_MONITOR_IP>`, `<IoT_MAC>`).

---

## 1. Hardware & Base System

- **Appliance**: Netgate 6100 running **pfSense Plus** (`router.bds.home.arpa`)
- **Hardware Acceleration & Monitoring**:
  - **Cryptographic Hardware**: Intel QAT (`qat`)
  - **Thermal Sensor**: Intel Core CPU (`coretemp`)
  - **PowerD**: `Hiadaptive`
  - **Firewall Maximum Table Entries**: `2,000,000` (accommodates pfBlockerNG DNSBL + GeoIP tables cleanly)
- **Administration**:
  - **WebGUI**: HTTPS only (with pfSense Anti-Lockout active on `LAN1`)
  - **SSH**: Enabled with **public-key authentication only** (`sshdkeyonly`)
  - **Config Backups**: Local backups (`config-router*.xml`, `filter-config-router*.xml`) are excluded via [.gitignore](../.gitignore) and never committed to Git.

### Installed Packages

| Package                    | Purpose                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| `pfBlockerNG`              | Unbound Python DNSBL ad/tracker blocking & GeoIP/threat IP filtering                     |
| `WireGuard`                | Remote access VPN (`tun_wg0`)                                                            |
| `haproxy` + `acme`         | Internal HTTPS reverse proxy with automated Let's Encrypt wildcard certificates (DNS-01) |
| `mDNS Bridge`              | Bridges Bonjour / mDNS discovery (`224.0.0.251` / `ff02::fb`) between `LAN1` and `VPN`   |
| `node_exporter`            | Exposes router metrics (`:9100`) for Prometheus + Grafana                                |
| `Traffic Totals` / `iperf` | Bandwidth tracking and local throughput diagnostics                                      |
| `nut`                      | Optional UPS monitoring integration (APC Back-UPS)                                       |

---

## 2. Interface Layout & Addressing

| Interface     | pfSense ID    | Device        | IPv4            | IPv6                                      | Notes                                                                                    |
| ------------- | ------------- | ------------- | --------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------- |
| **WAN1**      | `wan`         | `ix3`         | DHCP            | DHCPv6 (`IA_PD` only)                     | Primary Bouygues FTTH (temporarily behind Bbox DMZ; target direct external ONT VLAN 100) |
| **WAN2**      | `opt1`        | `ix2`         | DHCP            | Disabled                                  | Backup **Netgear LM1200** 4G LTE modem (`192.168.5.1`)                                   |
| **LAN1**      | `lan`         | `igc0`        | `10.92.64.1/22` | `Track Interface` (`WAN1`, Prefix ID `0`) | Internal network (`10.92.64.0/22` + tracked `/64`)                                       |
| **VPN**       | `opt5`        | `tun_wg0`     | `10.92.68.1/24` | Disabled _(endpoint dual-stack)_          | Assigned WireGuard tunnel interface (`MTU = 1420`)                                       |
| **LAN2–LAN4** | `opt2`–`opt4` | `igc1`–`igc3` | Unassigned      | Unassigned                                | Spare physical NICs reserved for future IoT / Guest segmentation                         |

### Virtual IPs (`Firewall > Virtual IPs`)

- **HAProxy VIP**: `10.92.64.254/22` (`IP Alias` on `LAN1`) — binds internal HTTPS services separately from the router WebGUI IP (`10.92.64.1`).
- **pfBlockerNG DNSBL VIP**: `10.10.10.1/32` (`IP Alias` on `LAN1`) — managed by pfBlockerNG.

---

## 3. Dual-WAN Failover (FTTH + Netgear LM1200 LTE)

### Gateways (`System > Routing > Gateways`)

- **`WAN_DHCP`** (`WAN1`, IPv4): Primary fiber gateway with a dedicated external monitor IP (`<WAN_MONITOR_IP>`) so gateway health does not rely solely on the local Bbox hop.
- **`WAN2_DHCP`** (`WAN2`, IPv4): Backup **Netgear LM1200** 4G LTE gateway with responsive health probes (`Probe Interval: 1000 ms`, `Alert Interval: 2000 ms`).
- **`WAN1_DHCP6`** (`WAN1`, IPv6): Pinned as **Default gateway IPv6** (explicitly avoiding ambiguity with IPv4-only `WAN2`).

### Gateway Group (`WAN`)

- **Members**: `WAN_DHCP` (**Tier 1**) + `WAN2_DHCP` (**Tier 5**)
- **Trigger Level**: `Member Down`
- **State Killing**: `Kill states for all lower-tier gateways` (`keep_failover_states: kill`) so active flows fail back cleanly to FTTH when fiber recovers.
- **Default Gateway IPv4**: Pinned to Gateway Group **`WAN`** — firewall rules leave `Gateway = Default`, so `IPv4+IPv6` (`inet46`) rules automatically use IPv4 failover AND IPv6 via `WAN1_DHCP6` without needing separate policy-routing rules.

### WAN Edge Hardening

- **Block bogon networks**: Enabled on both `WAN1` and `WAN2`.
- **Block private networks**: Left unchecked while `WAN1` sits behind the Bbox DMZ (`192.168.1.x`) and `WAN2` sits behind the Netgear LM1200 (`192.168.5.x`); re-enable on `WAN1` after migrating to the direct external ONT.

---

## 4. IPv6 Architecture

- **Global Networking (`System > Advanced > Networking`)**:
  - **Allow IPv6**: Enabled.
  - **Do not allow PD/Address release**: Enabled to keep the delegated prefix stable across reloads.
- **WAN1**: DHCPv6 in **Basic** mode with **Send IPv6 prefix hint** and **Request only an IPv6 prefix** (`IA_PD` only — `/64` behind Bbox, `/60` or `/56` on direct external ONT).
- **LAN1**: `Track Interface` → `WAN1`, Prefix ID `0`.
- **Router Advertisements (`Services > Router Advertisement > LAN1`)**:
  - **Router Mode**: `Unmanaged` (SLAAC).
  - **Provide DNS Configuration via RA Daemon**: Enabled (leaves DNS servers blank so `radvd` advertises `LAN1`'s tracked global IPv6 address via RDNSS and `bds.home.arpa` via DNSSL).

See [BOUYGUES_FIBER_PFSENSE.md](BOUYGUES_FIBER_PFSENSE.md) for Bouygues Bbox and future external ONT (VLAN 100) cutover steps.

---

## 5. DHCP (Kea) & DNS (Unbound + pfBlockerNG)

### Kea DHCPv4 (`Services > DHCP Server > LAN1`)

- **Backend**: Kea DHCP with **DNS Registration** and **Early DNS Registration** enabled (automatically registers static leases into Unbound under `*.bds.home.arpa`).
- **Logical Address Plan** (`10.92.64.0/22`):
  - `10.92.64.0/24` — Infrastructure (router, HAProxy VIP, NAS, Wi-Fi APs & extenders)
  - `10.92.65.0/24` — Trusted user devices (workstations, laptops, smartphones)
  - `10.92.66.0/24` — IoT devices (Hue bridge, smart plugs, cameras, speakers, TV, sensors)
  - `10.92.67.1`–`10.92.67.10` — Small dynamic DHCP pool for temporary/guest devices

### Unbound DNS Resolver (`Services > DNS Resolver`)

- **Interfaces**: Listens on all internal interfaces (port `53` + TLS port `853`); outgoing queries bound to `WAN1` and `WAN2`.
- **Hardening & Performance**: DNSSEC enabled, QNAME Minimization enabled, `hide-identity` & `hide-version` enabled, Prefetch & Prefetch DNS Key enabled, DNS-over-TLS upstream support enabled.
- **Split-Horizon Internal DNS**:
  - Local Host Overrides point internal management endpoints (e.g. `lte.bds.home.arpa` → `192.168.5.1`, Bbox UI → `192.168.1.254`) and internal reverse-proxied app hostnames (`*.<domain>` → `10.92.64.254`).
  - Custom option `private-domain: "<domain>"` prevents DNS rebinding errors for internal hostnames.

### pfBlockerNG (`Firewall > pfBlockerNG`)

- **DNSBL Mode**: **Unbound Python Mode** (`pre_validator`) with **Null Block (logging)** enabled — returns `0.0.0.0` (IPv4) and `::` (IPv6) cleanly without browser TLS/VIP timeouts on IPv6 clients.
- **Python Group Policy**: Used to exempt specific LAN devices from DNSBL ad-blocking while keeping full local DNS resolution (`*.bds.home.arpa`, `*.<domain>`) intact.
- **GeoIP / IP Feeds**: Floating auto-rules scoped cleanly to `WAN1, WAN2` (inbound `block`) and `LAN1, VPN` (DNSBL permit / outbound), avoiding rule generation on unused `LAN2`–`LAN4` interfaces.

### DNS & DoT Enforcement (IPv4 + IPv6)

- **IPv4 Port 53**: Transparent NAT Port Forward on `LAN1` and `VPN` redirects any non-router port `53` query to `10.92.64.1:53`.
- **IPv6 Port 53 & Dual-Stack DoT (853)**: Clients receive pfSense's `LAN1` IPv6 address via RDNSS; firewall rules allow only `LAN1 → lanip:53,853` (`inet46`) and reject direct external `53`/`853` traffic (avoiding broken TLS MITM redirects on port `853`).

---

## 6. Internal HTTPS Reverse Proxy (HAProxy + ACME)

- **Certificate Automation (`Services > Acme`)**: Issues and auto-renews a wildcard Let's Encrypt certificate (`*.<domain>`) using DNS-01 validation — **no WAN ports `80`/`443` are exposed to the internet**.
- **HAProxy Frontend (`Services > HAProxy`)**:
  - Binds exclusively to internal IP Alias **`10.92.64.254:443`** (HTTPS offloading, `X-Forwarded-Proto: https`).
  - Routes internal hostnames via Host-header ACLs to NAS services (Home Assistant `:8123`, Paperless-ngx `:8000`, Grafana `:3000`, Radicale `:5232`, Anki Sync `:8081`, DSM `:5001`, WebDAV `:5006`) and router WebGUI (`127.0.0.1:443`).
  - **Recommended Admin ACL**: Pair the router WebGUI backend action with a source-IP ACL matching only trusted admin hosts so non-admin LAN devices allowed to reach `10.92.64.254:443` cannot load the firewall login page.

---

## 7. Remote Access VPN (WireGuard + mDNS Bridge)

- **Tunnel (`tun_wg0`)**: Assigned to dedicated interface **`VPN` (`opt5`)** on `10.92.68.1/24` with **MTU `1420`** (set on both `Interfaces > VPN` and `VPN > WireGuard > Tunnels > tun_wg0` to prevent IPv6 WAN fragmentation/PMTUD blackholes; use `1420` or `1380` on mobile/cellular clients).
- **WAN Reachability**: `WAN1` permits UDP `51820` (`inet46`) to `(self)`, making WireGuard reachable over both IPv4 (Bbox DMZ / future ONT) and IPv6 (pfSense's `LAN1` tracked GUA, since `WAN1` is `IA_PD`-only).
- **Rule Placement**: The `WireGuard` Interface Group tab is kept **completely empty (0 rules)** with a warning separator, because pfSense evaluates Interface Group tabs _before_ assigned interface tabs; all VPN rules live cleanly on **`VPN` (`opt5`)**.
- **mDNS Bridge (`Services > mDNS Bridge`)**: Enabled across `LAN1` and `VPN` (IPv4 + IPv6) so HomeKit and Bonjour services remain discoverable over VPN.

---

## 8. Local Time (`ntpd`) & Monitoring (`node_exporter`)

- **NTP (`Services > NTP`)**: Active on `LAN1`, `VPN`, and `lo0` with ACLs permitting both `10.92.64.0/22` and `10.92.68.0/24`. Allows WAN-isolated IoT devices and VPN peers to keep accurate clocks locally without internet NTP access.
- **Prometheus (`Services > Prometheus Node Exporter`)**: Listens on `LAN1:9100`, restricted by firewall rules so only the Synology NAS (`10.92.64.3`) can scrape router metrics.

---

## 9. Hardened Dual-Stack Firewall Architecture

```mermaid
flowchart TD
    subgraph EvalOrder["pfSense Evaluation Order (First-Match Wins)"]
        F["1. Floating Rules (pfBlockerNG Auto: DNSBL on LAN1/VPN, GeoIP on WAN1/WAN2)"]
        G["2. WireGuard Interface Group (0 rules — falls through to VPN)"]
        I["3. Assigned Interface Tabs (WAN1, WAN2, LAN1, VPN)"]
        F --> G --> I
    end

    subgraph LAN1["LAN1 (10.92.64.0/22 + Tracked IPv6 /64)"]
        L1["Layer 1: IoT Isolation — local NTP (lanip:123) only, then reject WAN & router"]
        L2["Layer 2: Router (self) & HAProxy Shield — explicit admin/DNS/DoT/NTP/SNMP/NUT/metrics → reject all other (self)"]
        L3["Layer 3: Scoped Multicast — IPv4/IPv6 mDNS (fe80::/10 → ff02::fb), SSDP (ff02::c), IGMP, Deco discovery"]
        L4["Layer 4: Dual-Stack (inet46) Internet Egress Allowlist (src = LAN1 net)"]
        L5["Layer 5: Default Deny — logged reject inet46 any → any"]
        L1 --> L2 --> L3 --> L4 --> L5
    end

    subgraph VPN["VPN (opt5 / tun_wg0: 10.92.68.1/24)"]
        V1["Layer 1: Router Services (DNS, DoT, NTP, HAProxy, Admin SSH/WebGUI) → reject other (self)"]
        V2["Layer 2: LAN1 Internal Services (NAS apps, HomeKit, Cameras, mDNS)"]
        V3["Layer 3: Strict Internet Egress Allowlist (src = VPN net)"]
        V4["Layer 4: Default Deny — logged reject inet46 any → any"]
        V1 --> V2 --> V3 --> V4
    end
```

### Interface Policy Summary

- **WAN1 (`wan`)**: Silent `block` default-deny (logged). Permits only IPv4 `echoreq` → `wanip`, IPv6 `echoreq` → `(self)`, and WireGuard UDP `51820` (`inet46`) → `(self)`. _(pfSense's built-in hidden rules handle link-local DHCPv6 & ICMPv6 NDP, and stateful `keep state` passes PMTUD errors like `Packet Too Big` for outbound flows.)_
- **WAN2 (`opt1`)**: Silent `block` default-deny (logged). Permits only IPv4 `echoreq` and IPv4 WireGuard UDP `51820` → `opt1ip`.
- **LAN1 (`lan`)**: Strict dual-stack (`inet46`) allowlist using `reject` (logged) on internal denies so blocked ports and Happy Eyeballs IPv6→IPv4 fallbacks resolve in `<1 ms` instead of stalling 30s:
  1. **IoT Isolation (Top of Table)**: Permits local NTP (`lanip:123`) for `cameras`, `smartplugs`, and `hue`, then immediately `reject`s all other traffic from them before any pass rule. _(Same-subnet traffic to the NAS / Home Assistant is Layer 2 switched and unaffected.)_
  2. **Router `(self)` & HAProxy Shield**: Explicitly permits only required router ports (`lanip:22,443` admin, `10.92.64.254:443` HAProxy for trusted hosts/NAS, `lanip:9100` metrics from NAS, `lanip:53,853,123,161,3493` & ICMP from `LAN1`), then `reject`s all other `LAN1 → (self)` traffic.
  3. **Scoped Local Multicast**: Restricts mDNS (`224.0.0.251:5353`, `fe80::/10 → ff02::fb:5353`), SSDP (`239.255.255.250:1900`, `fe80::/10 → ff02::c:1900`), Synology SSDP (`5050`), GDM (`32412-32414`), IGMP (`224.0.0.1`, `224.0.0.22` with `allowopts`), and Deco discovery (`10.92.67.255:20002,9999`) strictly to multicast/broadcast destinations — never `destination: any`.
  4. **Curated Dual-Stack Egress**: HTTP (`80`), HTTPS & HTTP/3 QUIC (`443` TCP/UDP), NTP (`123`), SSH (`22`), SMTPS (`465`), SMTP Submission (`587`; raw port `25` blocked), IMAPS (`993`), Apple Push / iCloud / Wi-Fi Calling / FaceTime (`500`, `4500`, `2195-2197`, `5223`, `3478-3481` VoIP QoS placed _above_ `3482-3497`, `4398`, `16384-16403`), Spotify (`4070`), XMPP (`5222`), FCM/Siri (`5228-5230`), WhatsApp & Slack calls (VoIP QoS), WireGuard (`51820`), Zwift (`3022-3025`, `21587`), Cloud MQTT/TLS (`8883` for TV & air purifiers), and Nest Protect (`11095`).
- **VPN (`opt5`)**: Mirrors least-privilege isolation — explicit router services → `reject` other `(self)` → explicit NAS/camera/mDNS rules → curated internet egress → `reject` default-deny.

---

## 10. IoT IPv6 Containment & Future VLAN Roadmap

### Limitation on a Flat `/64` SLAAC Network

On `LAN1` (`Unmanaged` SLAAC), host aliases (`cameras`, `smartplugs`, `hue`) resolve via Kea DHCPv4 DNS registration (`A` records only). Any IoT device that obtains a SLAAC IPv6 address (especially RFC 4941 rotating privacy addresses) will not match an IPv4-only source alias.

### Immediate Mitigation (pfSense Plus Layer 2 Ethernet Rules)

1. Check **Diagnostics > NDP Table** to identify whether any WAN-blocked IoT device (`hue`, cameras, smart plugs) holds a global IPv6 address (`2001:...` / `2a01:...`).
2. For each IPv6-active IoT MAC, add a **Layer 2 Ethernet rule** (`Firewall > Rules > Ethernet > LAN1`):
   - **Action**: `Block` (Log)
   - **Ethertype**: `IPv6` (`0x86dd`)
   - **Source MAC**: `<IoT_MAC>`
   - **Destination MAC**: `<pfSense_LAN1_MAC>` _(blocks all routed IPv6 traffic hitting the default gateway — including rotating privacy addresses — without disrupting Layer 2 switched traffic to the NAS)_

### Long-Term Roadmap (Dedicated IoT VLANs)

Once migrated from the Bbox to a direct **Bouygues external ONT** (`/60` or `/56` prefix delegation) and a VLAN-capable switch (or utilizing the spare `LAN2`–`LAN4` NICs on the Netgate 6100):

- Place WAN-blocked IoT (`cameras`, `smartplugs`, `hue`) on a dedicated **IPv4-only IoT VLAN** (no IPv6 RA/prefix required; allow only stateful `LAN1`/NAS → IoT access and IoT → router NTP `123`).
- Place cloud-dependent IoT (`tv`, `nest-protect`, air purifiers, streaming boxes) on a separate IoT-Cloud VLAN tracking `WAN1` Prefix ID `1` (`/64`), enabling clean subnet-level IPv6 egress control.

---

## 11. Verification & Maintenance Checklist

```sh
# Dual-stack web & ICMP connectivity (from a trusted LAN host)
curl -4 -I https://cloudflare.com
curl -6 -I https://cloudflare.com
ping -c 3 1.1.1.1
ping6 -c 3 2606:4700:4700::1111

# DNS enforcement (local Unbound succeeds; direct external IPv6 DNS is rejected)
dig @router.bds.home.arpa AAAA google.com
dig +time=2 @2606:4700:4700::1111 google.com
```

- **IPv6 score**: Confirm `10/10` on `https://test-ipv6.com`.
- **Internal services**: Confirm HAProxy (`*.<domain>`), Prometheus scrape target (`router.bds.home.arpa:9100` `UP`), Home Assistant local control (Hue, smart plugs, cameras), and WireGuard over cellular (matching `VPN` rules in `Status > System Logs > Firewall`).
- **Backups**: Always export a full `Diagnostics > Backup & Restore` XML archive to encrypted offline storage before upgrades or rule changes, and never keep unencrypted config backups inside a Git working tree.

### Flashing Netgate 6100 (USB Serial Memstick on macOS)

Verify the target USB device identifier with `diskutil list` before writing (replace `/dev/rdisk4` and the image path as needed):

```sh
sudo diskutil unmountDisk /dev/rdisk4
sudo dd if=/path/to/pfSense-plus-memstick-serial-23.05.1-RELEASE-amd64.img of=/dev/rdisk4 bs=4m status=progress
sudo diskutil eject /dev/rdisk4
```

Default serial console login after flashing: `admin`.
