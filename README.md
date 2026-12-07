# Homelab Journey

Personal documentation of my homelab build and cybersecurity learning.

## Focus
- Privacy
- Self-Sovereignty
- Networking
- Servers
- Practical, hands-on learning
- Most of all, knowledge! Progress!!

## Current Status
Active

Last push was Oct 2026. Renamed the pool `Main` to `tank` and redid the datasets to match the layout I use for client builds, moved Immich and Paperless onto TrueNAS, got rid of Pi-hole, and set up Tailscale. Network details in [network.md](network.md).

## My Mini-Rack (6in/8u)
- 6-inch rack design by Mauker (on MakerWorld)
  - Beelink S12 Mini
    - Proxmox
      - Inten N100, 16GB RAM
      - CT 1** `docker`: Jellyfin
      - CT 1** Crafty Controller (Minecraft)
      - CT 2** Valheim server for friends, has its own Tailscale node for no-ports-open sharing
      - NixOS (VM) is my personal VPS, ssh target for all dev work
    - Backs up all guests to the NAS daily
  - ZimaBoard 2
    - TrueNAS CE
      - Intel N150, 16GB RAM, boots off a 500GB SSD in a USB enclosure
      - 64GB onboard flash unused (unreliable)
      - Install steps in [nas-install.md](nas-install.md)
      - Pool `tank`: ZFS mirror
        - 2x 8TB HDDs (~7.5TB usable)
        - family, users, photos, documents, backups, media, apps
        - Same layout as the T3 client builds so I can test my scripts on my own stuff first
      - Apps
        - Immich
        - Paperless-ngx
        - Tailscale (subnet router)
        - Excalidraw, IT-Tools, BentoPDF
        - SMB file shares for multiple users

- Standalone
  - UniFi UDR7
    - Router, DNS, only AP
  - External 8TB USB drive
    - Second copy of the NAS data
  - 5G Home Internet (If only it was failover...)

## Goals
- Clean, low-power homelab
  - 2.5 GbE internal networking
- Segmented layout (still not done)
- Real offsite backup (working on it)
