# UniFi Network (`unifi`)

UniFi Network controller — devices, clients, WLANs, networks, firewall, events, alarms, vouchers.

> Auto-generated reference. Configure: `its unifi setup`. For a command you can name, prefer live help `its unifi <resource> help` (always current) — read this file to discover what exists. [Index](./index.md)

## sites

### `its unifi sites`
List all UniFi sites. Surfaces the most common fields; pass --json for raw shape.
Flags: `--site` Site name override
```bash
its unifi sites
its unifi sites --watch
```

### `its unifi sites health`
Site health — WAN/WLAN/LAN subsystem status. Live health check across the resource's dependencies.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi sites health
its unifi sites health --watch
```

### `its unifi sites sysinfo`
Controller version, uptime, and IP addresses. Returns the controller version + uptime.
Flags: `--site` Site name override
```bash
its unifi sites sysinfo
```

## aps

### `its unifi aps`
AP radio stats across a site: channel, transmit power, utilisation, clients, retries and satisfaction. One row per radio; unavailable stats stay unknown.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Read every site

### `its unifi aps set-radio <ap>`
Change one radio on an access point: transmit power, channel and/or width. Reads the AP, changes only that band's radio_table entry and sends the full radio_table back. Preview (current -> new) without --confirm; reads back after.
Flags: `--band <2g|5g|6g>` Radio band · `--power` Transmit power: auto, low, medium, high or a number of dBm · `--channel` Channel number valid for the band, or auto · `--width <20|40|80|160>` Channel width in MHz · `--confirm` Apply the change · `--site` Site code, ID or friendly name
```bash
its unifi aps set-radio "Office AP" --band 5g --power low --channel 36 --site hq --confirm
```

## devices

### `its unifi devices`
List all UniFi devices with name, MAC, IP, type, state, uptime, clients.
Flags: `--type <ap|switch|gateway|all>` Filter by type · `--site` Site code, ID or friendly name · `--all-sites` Sweep every site and include the site on each row
```bash
its unifi devices
its unifi devices --site "Office"
its unifi devices --watch
```

### `its unifi devices get <mac>`
Get device detail by MAC address or exact device name. Ports include link speed, duplex and error counts; see `devices ports` for the full per-port table.
Flags: `--site` Site name override
```bash
its unifi devices get <mac>
```

### `its unifi devices ports <device>`
Per-port view of a switch: speed, duplex, PoE, STP state, port profile, native VLAN and tagged VLANs (all | none | list), error/drop counters and which online clients sit on each port. Flags copper ports up below 1000 Mbit or at half duplex.
Flags: `--site` Site name override · `--degraded` Only ports below gigabit, at half duplex, with errors, or silent (up but nothing received)
```bash
its unifi devices ports "Office Switch" --site hq
its unifi devices ports 74:ac:b9:12:34:56 --degraded
```

### `its unifi devices restart <mac>`
Restart a device by MAC address. Stop + start in one call.
Flags: `--confirm` Confirm the restart · `--site` Site name override
```bash
its unifi devices restart 78:45:58:aa:bb:cc --confirm
its unifi devices restart <mac> --confirm
```

### `its unifi devices locate <mac>`
Toggle locate LED on a device. Flash the device's locate LED.
Flags: `--enable` Enable locate LED (default true, pass --no-enable to disable) · `--site` Site name override
```bash
its unifi devices locate 78:45:58:aa:bb:cc --enable --confirm
its unifi devices locate 78:45:58:aa:bb:cc --confirm
its unifi devices locate <mac> --confirm
its unifi devices locate <mac> --json --confirm
```

### `its unifi devices upgrade <mac>`
Trigger firmware upgrade on a device. Trigger a firmware upgrade.
Flags: `--confirm` Confirm the upgrade · `--site` Site name override
```bash
its unifi devices upgrade 78:45:58:aa:bb:cc --confirm
its unifi devices upgrade <mac> --confirm
```

### `its unifi devices provision <mac>`
Force re-provision a device. Force the device to re-pull its provisioning.
Flags: `--site` Site name override
```bash
its unifi devices provision 78:45:58:aa:bb:cc --confirm
its unifi devices provision <mac> --confirm
its unifi devices provision <mac> --json --confirm
```

### `its unifi devices power-cycle`
PoE power cycle a switch port. Cycle PoE on a port. --confirm required.
Flags: `--mac` Switch MAC address · `--port` Port index to power cycle · `--confirm` Confirm the power cycle · `--site` Site name override
```bash
its unifi devices power-cycle --mac 78:45:58:aa:bb:cc --port 7 --confirm
its unifi devices power-cycle --mac <mac> --port 5
```

### `its unifi devices set-port-profile <switch>`
Set one switch port's port profile. Reads the switch, changes only that port's profile and sends the full port_overrides array back with every other port untouched. Preview (current -> new) without --confirm; reads back after.
Flags: `--port` Port number · `--profile` Port profile name or id (see port-profiles list) · `--confirm` Apply the change · `--site` Site name override
```bash
its unifi devices set-port-profile "Office Switch" --port 7 --profile Cameras --site hq --confirm
```

### `its unifi devices leds`
Toggle all site LEDs on or off. Toggle the controller's status LEDs.
Flags: `--enable` Enable LEDs (true/false) · `--site` Site name override
```bash
its unifi devices leds --enable --confirm
its unifi devices leds --confirm
its unifi devices leds off --confirm
its unifi devices leds off --json --confirm
```

### `its unifi devices poe`
PoE power summary for all switches. Returns the PoE budget + per-port consumption.
Flags: `--site` Site name override
```bash
its unifi devices poe
```

## clients

### `its unifi clients`
List online clients. Surfaces the most common fields; pass --json for raw shape.
Flags: `--filter <wired|wireless|all>` Filter by connection type · `--site` Site code, ID or friendly name · `--all-sites` Sweep every site and include the site on each row
```bash
its unifi clients
its unifi clients --filter wireless
its unifi clients --filter wired
```

### `its unifi clients get <mac>`
Get client detail by MAC address. Pass the id (or any natural identifier) as the positional arg.
Flags: `--site` Site name override
```bash
its unifi clients get <mac>
```

### `its unifi clients search <query>`
Search all known clients by name, hostname, IP, or MAC. Substring match across the most relevant fields; case-insensitive.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi clients search "jane"
```

### `its unifi clients locate [query]`
Show the current site, switch/AP and switch port for matching clients. This is network-location evidence, not attendance; --include-offline returns clearly marked last-known locations.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site · `--include-offline` Include saved clients at their last-known location
```bash
its unifi clients locate scanner --all-sites
its unifi clients locate --all-sites --filter type=wired
its unifi clients locate tony --all-sites --include-offline
```

### `its unifi clients inventory`
List the controller's saved client inventory, including offline devices and last AP/switch by name. Merges rest/user with stat/alluser for hostnames.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site

### `its unifi clients set-alias <mac> [alias]`
Set or clear a saved client's alias. Writes to the controller's known-client inventory.
Flags: `--site` Site code, ID or friendly name · `--clear` Clear the alias · `--confirm` Confirm the write
```bash
its unifi clients set-alias aa:bb:cc:dd:ee:ff "Warehouse scanner" --confirm
its unifi clients set-alias aa:bb:cc:dd:ee:ff --clear --confirm
```

### `its unifi clients set-note <mac> [note]`
Set or clear a saved client's note. Writes to the controller's known-client inventory.
Flags: `--site` Site code, ID or friendly name · `--clear` Clear the note · `--confirm` Confirm the write
```bash
its unifi clients set-note aa:bb:cc:dd:ee:ff "Owned by Goods In" --confirm
its unifi clients set-note aa:bb:cc:dd:ee:ff --clear --confirm
```

### `its unifi clients set-fixed-ip <mac> [ip]`
Give a known client a fixed IP (a DHCP reservation), or --clear it. The network is the one whose subnet holds the IP; refuses an IP another client already has reserved. Reads it back. The client picks it up at its next DHCP renewal (reconnect it to hurry).
Flags: `--site` Site code, ID or friendly name · `--clear` Remove the fixed IP · `--confirm` Confirm the write
```bash
its unifi clients set-fixed-ip aa:bb:cc:dd:ee:ff 10.1.20.50 --site Head Office --confirm
its unifi clients set-fixed-ip aa:bb:cc:dd:ee:ff --clear --confirm
```

### `its unifi clients block <mac>`
Block a client by MAC address. Blocks a client. Reversible via `unblock`.
Flags: `--confirm` Confirm the block · `--site` Site name override
```bash
its unifi clients block a4:83:e7:11:22:33 --confirm
its unifi clients block <mac>
```

### `its unifi clients unblock <mac>`
Unblock a client by MAC address. Re-allows a previously blocked client.
Flags: `--site` Site name override
```bash
its unifi clients unblock a4:83:e7:11:22:33 --confirm
its unifi clients unblock <mac> --confirm
its unifi clients unblock <mac> --json --confirm
```

### `its unifi clients reconnect <mac>`
Force reconnect a client. Force a client to disassociate + re-auth.
Flags: `--site` Site name override
```bash
its unifi clients reconnect a4:83:e7:11:22:33 --confirm
its unifi clients reconnect <mac> --confirm
its unifi clients reconnect <mac> --json --confirm
```

### `its unifi clients offline`
List recently disconnected clients. Returns recently-disconnected clients.
Flags: `--hours` Look-back period in hours (default 24) · `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi clients offline
```

## guests

### `its unifi guests authorise <mac>`
Authorise a guest WiFi client. Permits a guest network device.
Flags: `--minutes` Duration in minutes · `--up` Upload speed limit (Kbps) · `--down` Download speed limit (Kbps) · `--megabytes` Data transfer limit (MB) · `--site` Site name override
```bash
its unifi guests authorise a4:83:e7:11:22:33 --minutes 1440 --confirm
its unifi guests authorise a4:83:e7:11:22:33 --minutes 480 --down 5000 --up 1000 --confirm
its unifi guests authorise <mac> --minutes 1440 --confirm
its unifi guests authorise <mac> --minutes 1440 --json --confirm
```

### `its unifi guests unauthorise <mac>`
Revoke guest WiFi authorisation. Revokes a guest authorisation.
Flags: `--site` Site name override
```bash
its unifi guests unauthorise a4:83:e7:11:22:33 --confirm
its unifi guests unauthorise <mac> --confirm
its unifi guests unauthorise <mac> --json --confirm
```

## networks

### `its unifi networks`
List networks and VLANs. Surfaces the most common fields; pass --json for raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site and include the site on each row
```bash
its unifi networks
its unifi networks --watch
```

## wlans

### `its unifi wlans`
List WiFi SSIDs. Surfaces the most common fields; pass --json for raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site and include the site on each row
```bash
its unifi wlans
its unifi wlans --watch
```

### `its unifi wlans get <wlan>`
Wi-Fi radio settings for one SSID: minimum data rate per band, 802.11r fast roaming, BSS transition, DTIM, U-APSD. Band steering is per AP, not per WLAN — see `devices get`.
Flags: `--site` Site name override
```bash
its unifi wlans get 6f2a9c14
```

### `its unifi wlans set <wlan_id>`
Change Wi-Fi radio settings on an SSID. Applying WLAN changes re-provisions the access points and drops Wi-Fi clients briefly. Previews without --confirm.
Flags: `--min-rate-2g` 2.4 GHz minimum data rate, kbps (1000|2000|5500|6000|9000|11000|12000|18000|24000|36000|48000|54000) · `--min-rate-5g` 5 GHz minimum data rate, kbps (6000|9000|12000|18000|24000|36000|48000|54000) · `--fast-roaming <on|off>` 802.11r fast roaming · `--bss-transition <on|off>` BSS transition (802.11v) · `--dtim-2g` 2.4 GHz DTIM period, 1-255 · `--dtim-5g` 5 GHz DTIM period, 1-255 · `--site` Site name override · `--confirm` Apply the change
```bash
its unifi wlans set 6f2a9c14 --min-rate-2g 6000 --confirm
its unifi wlans set 6f2a9c14 --fast-roaming on --dry-run
```

### `its unifi wlans toggle <wlan_id>`
Enable or disable a WiFi SSID. Pass exactly one of --enable or --disable. Idempotent; reads the SSID back to confirm.
Flags: `--enable` Enable the SSID · `--disable` Disable the SSID · `--site` Site name override
```bash
its unifi wlans toggle 6f2a9c14 --enable --confirm
its unifi wlans toggle 6f2a9c14 --disable --confirm
its unifi wlans toggle <wlan-id> --confirm
its unifi wlans toggle <wlan-id> --enable --confirm
```

### `its unifi wlans password <wlan_id>`
Update WiFi password for an SSID. Rotate a PSK / passphrase. Disconnects every client on the SSID — use --confirm.
Flags: `--passphrase` New WiFi passphrase (prefer --passphrase-file) · `--passphrase-file` Read the new WiFi passphrase from a file · `--site` Site name override · `--confirm` Confirm the PSK rotation
```bash
its unifi wlans password 6f2a9c14 --passphrase "new-passphrase-here" --confirm
its unifi wlans list
its unifi wlans password <wlan-id> --passphrase "new-password" --confirm
```

## firewall

### `its unifi firewall`
List firewall rules. Surfaces the most common fields; pass --json for raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site and include the site on each row
```bash
its unifi firewall
its unifi firewall --watch
```

### `its unifi firewall groups`
List firewall groups. List groups for a resource.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site and include the site on each row
```bash
its unifi firewall groups
```

## routes

### `its unifi routes`
List static routes. Surfaces the most common fields; pass --json for raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site and include the site on each row
```bash
its unifi routes
its unifi routes --watch
```

## portforwards

### `its unifi portforwards`
List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi portforwards
its unifi port-forwards
its unifi portforwards --site t7kq3dcp
```

### `its unifi portforwards toggle <id>`
Enable or disable a WAN port-forward rule — close an internet-exposed forward. Pass --enable or --disable.
Flags: `--enable` Enable the rule · `--disable` Disable the rule (close the forward) · `--site` Site name override · `--confirm` Confirm the change
```bash
its unifi portforwards toggle <id> --disable --confirm
```

## port-forwards

### `its unifi port-forwards`
List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi portforwards
its unifi port-forwards
its unifi portforwards --site t7kq3dcp
```

### `its unifi port-forwards toggle <id>`
Enable or disable a WAN port-forward rule — close an internet-exposed forward. Pass --enable or --disable.
Flags: `--enable` Enable the rule · `--disable` Disable the rule (close the forward) · `--site` Site name override · `--confirm` Confirm the change
```bash
its unifi portforwards toggle <id> --disable --confirm
```

## ports

### `its unifi ports`
List every WAN port-forward rule — your inbound attack surface. Columns: WAN port → forward IP:port, protocol and source restriction ("any" = open to the whole internet). Pass --json for the raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi portforwards
its unifi port-forwards
its unifi portforwards --site t7kq3dcp
its unifi ports
its unifi ports --watch
```

## events

### `its unifi events`
List recent events. Surfaces the most common fields; pass --json for raw shape.
Flags: `--hours` Look-back period in hours (default 24) · `--limit` Maximum number of events (default 50) · `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi events --hours 1
its unifi events --hours 1 --watch
```

## alarms

### `its unifi alarms`
List alarms with archived status. Surfaces the most common fields; pass --json for raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi alarms
its unifi alarms --watch
```

### `its unifi alarms count`
Count active (non-archived) alarms. Returns per-site and total counts with --all-sites.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi alarms count
```

### `its unifi alarms archive`
Archive all alarms. Archive (soft-delete) the record. Reversible.
Flags: `--confirm` Confirm archiving all alarms · `--site` Site name override
```bash
its unifi alarms archive --confirm
```

## rogue

### `its unifi rogue`
List detected rogue access points. Surfaces the most common fields; pass --json for raw shape.
Flags: `--hours` Look-back period in hours (default 24) · `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi rogue
its unifi rogue --watch
```

## vouchers

### `its unifi vouchers`
List guest WiFi vouchers. Surfaces the most common fields; pass --json for raw shape.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site
```bash
its unifi vouchers
its unifi vouchers --watch
```

### `its unifi vouchers create`
Create guest WiFi vouchers. Idempotent on duplicate names — use update/edit to mutate an existing record.
Flags: `--minutes` Voucher duration in minutes · `--count` Number of vouchers to create (default 1) · `--quota` Number of uses per voucher (0 = unlimited, default 0) · `--note` Note to attach to the vouchers · `--site` Site name override
```bash
its unifi vouchers create --count 10 --minutes 1440 --note "Reception" --confirm
its unifi vouchers create --minutes 1440 --count 5 --confirm
its unifi vouchers create --minutes 1440 --count 5 --json --confirm
```

### `its unifi vouchers revoke <id>`
Revoke/delete a guest voucher. Reverse an assignment. --confirm where required.
Flags: `--confirm` Confirm the revocation · `--site` Site name override
```bash
its unifi vouchers revoke 6f2a9c14 --confirm
its unifi vouchers list
its unifi vouchers revoke <voucher-id> --confirm
```

## dashboard

### `its unifi dashboard`
Comprehensive site overview — health, devices, clients, alarms.
Flags: `--site` Site name override
```bash
its unifi dashboard
its unifi dashboard --watch
```

## port-profiles

### `its unifi port-profiles`
List switch port profiles with what they forward, their native network and tagged VLANs (all | none | list).
Flags: `--site` Site name override · `--all-sites` List across every site
```bash
its unifi port-profiles list --site hq
```

## audit

### `its unifi audit`
Audit RF and firewall/VLAN posture — co-channel overlap, unisolated VLANs, insecure WiFi defaults.
Flags: `--site` Site code, ID or friendly name · `--all-sites` Sweep every site

## snmp

### `its unifi snmp`
SNMP setting per site: on/off, versions (v1/v2c/v3) and whether a community is set. The community itself is never shown. Without --site, one row per site.
Flags: `--site` Site code, ID or friendly name (default: all sites)
```bash
its unifi snmp
its unifi snmp --site "Head Office"
```

### `its unifi snmp set`
Turn SNMP (v1/v2c) on for one site, optionally setting the community. Dry run unless --confirm; reads it back after the write. The community is never printed.
Flags: `--site` Site code, ID or friendly name (required) · `--enable` Turn SNMP on · `--community` Community string to set · `--v2c` Use v1/v2c (the only mode this sets; same as --enable) · `--confirm` Confirm the write
```bash
its unifi snmp set --site "Head Office" --enable --community <community>
its unifi snmp set --site "Head Office" --enable --community <community> --confirm
```
