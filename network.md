# Networking Notes
How the network is set up today. It's one flat network, no VLANs yet. Plans and todos are in [goals.md](goals.md).

## Layout
- UniFi UDR7 does everything: router, gateway, DHCP, DNS, and it's the only AP
  - x.x.x.0/24, gateway x.x.x.1

## Addresses
| Host | IP | Notes |
|---|---|---|
| UDR7 | x.x.x.1 | Gateway + DNS |
| Proxmox (Beelink) | x.x.x.28 | |
| Valheim (CT 200) | x.x.x.50 | |
| TrueNAS (ZimaBoard) | x.x.x.133 | Everything hard-codes this one, needs to stay fixed |
| docker (CT 100) | x.x.x.216 | DHCP reservation, Jellyfin |

## DNS
- UniFi DNS sent out to CloudFlare `1.1.1.1`, nothing special
- Ad blocking on the UDR7
- Tailscale handles my services through MagicDNS and services for each application I serve

## Remote Access (Tailscale)
- No port forwards. Tailscale is the only way in.
- The Tailscale app on TrueNAS (`nas`) is the subnet router
  - Advertises x.x.x.0/24 and nothing else. No exit node
  - Accept routes is off (it's already on the LAN, accepting its own route would loop)
  - Catch: if the NAS is down, remote access is down too
- Replaced the default allow-all policy with real ACLs
  - Me: everything
  - My partner: Immich, Paperless, Homepage, Jellyfin and the SMB shares. Can't get to Proxmox, the TrueNAS UI or UniFi
  - Friends: Valheim only. CT 200 is its own tailnet node shared with them, it's not part of the subnet route, so they never see the LAN

## Storage Traffic
- NFS for machines, SMB for people
- NFS uses UID/GID 3*** so the containers on Proxmox map cleanly
- Proxmox backups go to `tank/backups/proxmox`
  - vzdump every day at noon, all guests, keeps 3 daily / 1 weekly / 2 monthly
- CT 1** still mounts photos over NFS for the old Immich. That export goes away once I delete it

## VPN
- Proton VPN
  - Configured WireGuard client through UniFi Network.
