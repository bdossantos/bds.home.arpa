# Bouygues Telecom Fiber with pfSense

ISP-specific WAN configuration for Bouygues Telecom FTTH on a **Netgate 6100** running **pfSense Plus**, covering both the current temporary setup behind a Bbox Wi-Fi 6 / 6E / 7 and the target direct external ONT bypass (VLAN 100).

For the complete firewall, dual-WAN failover, DNS/pfBlockerNG, HAProxy, and WireGuard VPN architecture, see [PFSENSE_SETUP.md](PFSENSE_SETUP.md).

---

## Temporary Setup (Behind Bbox Wi-Fi 6 / 6E / 7)

Until an external ONT is installed, the Bbox (`192.168.1.254`) terminates the fiber and forwards IPv4 via DMZ (`192.168.1.1`) while delegating an IPv6 `/64` prefix to pfSense via DHCPv6-PD.

### 1. Bbox Configuration (`http://mabbox.bytel.fr` or `http://192.168.1.254`)

- Confirm IPv6 is active on the Bbox dashboard (Bouygues typically assigns a `/60` or `/56`; the Bbox delegates up to three `/64` slots to downstream routers).
- **IPv4 DMZ**: Assign pfSense `WAN1` (`192.168.1.1`) to the Bbox DMZ with the IPv4 firewall disabled.
- **DHCPv6 Server & Prefix Delegation**: Go to **Réglages avancés** → **DHCP • IPv6**:
  - Enable **Annonce du serveur DHCPv6** (**ON** — required so the Bbox DHCPv6 server delegates a `/64` to pfSense `WAN1`).
  - Under **Délégation de préfixe IPv6**, enable **`Auto`** mode (or add a static delegation entry binding prefix slot **`1`** to pfSense's `WAN1` MAC / `192.168.1.1` if return routing fails).
- **IPv6 Firewall**: Go to **Réglages avancés** → **Pare-feu IPv6** and set the security level to **`Faible`** (DMZ is IPv4-only; pfSense acts as the stateful IPv6 firewall).

### 2. pfSense Configuration (Netgate 6100)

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
  - **`LAN1`**: Use a strict dual-stack (`IPv4+IPv6`) egress allowlist (`Source = LAN1 subnets`, `Gateway = Default`) with IoT WAN-block rules at the top and explicit router `(self)` protection — avoid a catch-all `IPv6 * allow-any` rule. See [PFSENSE_SETUP.md](PFSENSE_SETUP.md) for the full pfSense setup, firewall architecture, and IoT IPv6 containment guide.
  - **`WAN1`**: Keep default deny-inbound active with `Block bogon networks` enabled (pfSense automatically passes link-local DHCPv6 UDP `546`/`547` and required ICMPv6 Neighbor Discovery). Only ICMPv4/ICMPv6 `echoreq` and WireGuard UDP `51820` (`IPv4+IPv6`) are permitted inbound.

### Troubleshooting Notes (Bbox)

- **`LAN1` has no global IPv6 address & `radvd` is not listed in `Status > Services`**: Inspect `/var/etc/dhcp6c_wan.conf`; if `prefix-interface` is missing inside `id-assoc pd 0`, confirm `LAN1` `IPv6 Prefix ID` is `0`, save `LAN1`, then re-save/apply `WAN1`.
- **`NoAddrsAvail` in `dhcp6c` logs**: Ensure **Request only an IPv6 prefix** is checked on `WAN1`.
- **`NoPrefixAvail` in `dhcp6c` logs**: The Bbox's 3-slot `/64` delegation pool is full from repeated retries/DUID changes — reboot the Bbox.
- **LAN1 gets a global IPv6 address, pings leave `WAN1`, but no replies return**: Confirm Bbox **Pare-feu IPv6** is `Faible`, then reboot the Bbox or bind prefix slot `1` statically to pfSense in the Bbox UI so the Bbox installs the return route to pfSense's `fe80::` link-local address.

---

## Future Migration (Direct External ONT — Decommissioning the Bbox)

### 1. Obtaining an External ONT from Bouygues

- Request an external ONT via **Bouygues support chat** (client portal / app).
- The optical SFP transceiver inside a Bbox Wi-Fi 6 / 6E / 7 is passive and cannot be moved into pfSense.
- Match the ONT to your line technology: **XGS-PON / Débit+** uses the 10G **Nokia XS-010X-Q** ONT; **GPON** lines use a GPON ONT.

### 2. pfSense Cutover Settings (`WAN1`)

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
