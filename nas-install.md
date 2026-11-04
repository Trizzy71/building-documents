# NAS Install — ZimaBoard 2 + TrueNAS CE

Step-by-step on the TrueNAS CE install. Merged from the old standalone
`zimaboard-truenas-ce-nas` repo, which was documenting the same box as
[goals.md](goals.md) and [network.md](network.md).

## Sourcing TrueNAS CE
- Download: https://www.truenas.com/download/ (consider supporting the company)
- Specific versions: https://www.truenas.com/docs/softwarestatus/

## Creating installation media
- BalenaEtcher for a live USB: https://github.com/balena-io/etcher
- Used Ventoy instead, copying the ISO to a USB drive that already had Ventoy on it
  - Probably not the optimal install method, but Ventoy is cool
  - https://github.com/ventoy/Ventoy

## BIOS settings for the ZimaBoard
- Boot Mode: UEFI
- SATA Mode: AHCI
- Boot Order: USB first

--- GUIDE IN PROGRESS: nothing past BIOS config documented yet ---
