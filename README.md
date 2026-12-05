# Proxmox VE 9 — Homelab Infrastructure Documentation

> **Public / GitHub version** — sanitised for public sharing. Sensitive details (real IPs, MAC addresses, WAN details and account identifiers) are replaced with placeholders. Maintain the full internal version separately.

| | |
|---|---|
| **Maintainer** | `<MAINTAINER>` |
| (Homelab) |
| **Last updated** | 4 December 2026 (live audit: network scan, Home Assistant API, Proxmox API) |
| **Document version** | 3.4 |
| **Proxmox VE version** | **9.3.1** on all three nodes (API-verified 4 Dec 2026; was 9.2.21) · kernel/ZFS/HA-manager values below from 23 Nov, not re-verified · running kernel `7.0.14-17-pve` (installed: `-17` + `-26`; reboot onto `-26` pending — the 20 Nov power cut may already have done it, confirm `uname -r`) · ZFS 2.4.4 · pve-ha-manager 5.2.5 |
| **Cluster name** | `<CLUSTER-NAME>` — three nodes |
| **Classification** | Internal — Homelab |

> **v3.0 scope note.** Full re-baseline from live per-node exports (`pve-export-<node>-20261009-*.txt`, 9 Oct 2026) plus the changes of 8–11 October. Supersedes the v2.0/v2.1 working-notes sections. Major changes: **Nextcloud rebuilt** from VM 111 (TurnKey appliance) to HA LXCs CT 131–134 on pve2/pve3 behind Cloudflare Tunnel (VM 111 retired); **zero router port-forwards**; three Cloudflare tunnels; Pi-hole split DNS removed; per-guest firewalls on CT 131/132/141; HA extended to the Nextcloud stack with pvesr to pve3; **memory re-balanced on pve2** (ARC cap, swappiness, VM 113 downsized); `datacenter.cfg` cleaned; pve3 now also hosts the LLM services (CT 123–125), Paperless (126), Gitea (127), ACME issuer (129) and the fitness app (130); every guest re-inventoried from `pct config`/`qm config`. Nextcloud-specific build and operations detail lives in `nextcloud-INTERNAL.md`; this document carries the cluster view.
>
> **v3.3 (1 Nov 2026).** `phobos.local` retired; Local DNS completed (37 records per Pi-hole); VM 111 destroyed; old kernels purged; swappiness on all nodes; CT 112 library and photo copy excluded from vzdump; Wazuh re-count and tuning (31 agents); Kuma push token and Euro-Office `ds` password rotated; Cloudflare WAF scanner rule extended. Detail in §9.
>
> **v3.4 (23 Nov 2026).** 20 Nov power cut: pve3's Gitea and Paperless NFS mounts and the RAG CIFS mount failed at boot and stayed down ~70 h. All pve3 network mounts now automount (§6 corrected — the "automount only" claim had been true for `/mnt/media` alone). Wazuh rule 100130; Kuma monitors for Gitea and Paperless. Detail in §9.

---

## Related documents

- **`ARCHITECTURE.md`** — compact topology/inventory reference (kept in step with this document).
- **`TASKS_REMINDERS.md`** — live backlog (supersedes the old Appendix E backlog table; §12 E now points there).
- **`nextcloud-INTERNAL.md`** — Nextcloud on CT 131–134: build, config, backups, failover, gotchas.
- **`eurooffice-nextcloud-INTERNAL.md`** — Euro-Office DocumentServer (CT 141) integration.
- **`nextcloud-family-storage-INTERNAL.md`** — family SMB storage model behind Nextcloud External Storage.
- **`backup-restore-runbook.md`** — vzdump, snapshot and ZFS restore procedures.
- **`hybrid-llm-runbook-v2.md`** — LLM stack (CT 123–125 + Fedora Ollama).
- **`claude/learnings-and-gotchas.md`** — cross-cutting lessons (symptom → cause → rule).
- **`wazuh-INTERNAL.md`** — Wazuh SIEM runbook: agents, groups, FIM/whodata, auditd, email relay, SCA, operations.

## Table of contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Storage](#3-storage)
4. [Compute inventory](#4-compute-inventory)
5. [Networking](#5-networking)
6. [SMB / NFS / NAS layer](#6-smb--nfs--nas-layer)
7. [Security & remote access](#7-security--remote-access)
8. [Operational runbook](#8-operational-runbook)
9. [Change log & known issues resolved](#9-change-log--known-issues-resolved)
10. [Explain like I'm 5](#10-explain-like-im-5)
11. [References](#11-references)
12. [Appendices](#12-appendices)

---

## 1. Overview

A **three-node** Proxmox VE 9 cluster (`<CLUSTER-NAME>`) runs LXC containers and a small number of KVM VMs for Homelab's homelab and internal services: file sharing (SMB/NFS), a private cloud (Nextcloud + Euro-Office), photo backup (Immich), media streaming with GPU transcode (Plex), Usenet automation (the *arr stack), DNS ad-blocking, home automation, password management, ebooks and audiobooks, document management (Paperless), self-hosted Git (Gitea), and a hybrid local-LLM stack. A Raspberry Pi 4 (`eagle`) sits **outside** the cluster providing monitoring (Uptime Kuma) and out-of-band SMS alerting over LTE.

Everything public is published through **Cloudflare Tunnel**; administration is **Tailscale + LAN only**. There are no inbound port-forwards on the router.

### Why Proxmox VE?

Debian-based, open-source, KVM + LXC under one UI/API, with first-class ZFS, clustering, replication and HA — comparable enterprise features without VMware's licensing.

### Why ZFS?

End-to-end checksumming, copy-on-write snapshots, LZ4 compression, send/receive replication (the basis of both `pvesr` and syncoid), and online RAIDZ expansion in PVE 9.

### Why LXC over VMs for most workloads?

Containers share the host kernel: lighter, faster to boot, and directly replicable as ZFS subvols. VMs remain only where a separate kernel or OS image is required: **Home Assistant OS** (VM 113), **Windows 11** (VM 150) and the **Wazuh** manager (VM 130). The October 2026 Nextcloud rebuild removed the last appliance VM (VM 111, now destroyed).

### Node roles

| Node | Role |
|---|---|
| `pve` | Bulk storage (58 TB RAIDZ1) and NFS exporter; NAS, media acquisition, Pi-hole primary, ebook/audiobook stacks |
| `pve2` | Primary for HA workloads: Nextcloud stack, Vaultwarden, Home Assistant; Immich; Pi-hole secondary; Tailscale router |
| `pve3` | Compute and GPU node (24-core, 64 GB, Arc A310): Plex, LLM services, Immich ML, Paperless, Gitea, Windows 11, Wazuh; HA failover target for Nextcloud |

---

## 2. Architecture

### Physical hardware

**pve and pve2** — **HPE ProLiant MicroServer Gen10** (AMD, not Gen10 Plus):

| Component | pve | pve2 |
|---|---|---|
| CPU | AMD Opteron X3421 APU — 4 cores, 2.1/3.4 GHz, Radeon R7 iGPU | same |
| RAM | **32 GB** DDR4 ECC (30 GiB usable) — upgraded from 16 GB | **32 GB** DDR4 ECC |
| ZFS ARC cap | 10 GiB | **6 GiB** (reduced 11 Oct 2026 — §8 *Memory management*) |
| Data disks | 4 × 16 TB Seagate Exos `ST16000NM001G` RAIDZ1 → pool `tank` 58.2 T raw | 4 × 4 TB HPE `MB004000GWFWB` RAIDZ1 → pool `tank` 14.5 T raw |
| Boot / `local-lvm` | Samsung 870 QVO 1 TB (root 96 G, thinpool 794 G) | SK hynix 250 GB (root 68 G, thinpool 137 G) |
| Management NIC | `enp3s0f1` → `vmbr0` (`enp3s0f0` unused, down) | `enp3s0f1` → `vmbr0` (`enp3s0f0`, `ens2f0/f1` unused) |
| Storage NIC | `ens2` 10 GbE, MTU 9000 | `ens2` 10 GbE, MTU 9000 |
| Out-of-band | None — no iLO on Gen10 non-Plus | None |

**pve3** — **Minisforum MS-02 Ultra** (joined July 2026):

| Component | Specification |
|---|---|
| CPU | Intel Core Ultra 9 285HX (24 cores) |
| RAM | 64 GB DDR5 ECC (62 GiB usable) · ARC cap **8 GiB** (12 → 8 on 11 Oct 2026) |
| iGPU | Arrow Lake integrated, PCI `0000:00:02` — **passed through to VM 150** (`hostpci0 … x-vga=1`) |
| dGPU | **Intel Arc A310 (DG2)** — render node `renderD129`; shared by CT 122 (Plex) and CT 125 (Immich ML / OpenVINO) |
| Data disk | **Single** Sabrent Rocket 4.0 1 TB NVMe → pool `tank` 928 G (no redundancy — second NVMe to be mirrored in once prices stabilise) |
| Boot / `local-lvm` | Micron 512 GB NVMe (root 96 G, thinpool 349 G) |
| NICs | `nic0` → `vmbr0` (management); `nic1` 10 GbE storage fabric, MTU 9000; `nic2`/`nic3` unused |
| Known quirk | Thunderbolt/USB4 PCIe AER storm under `intel_iommu=on` — mitigated (BIOS update + `pcie_aspm=off` + thunderbolt blacklist). `GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt pcie_aspm=off"` confirmed 1 Nov 2026; confirm the blacklist and absence of AER at the next reboot (kernel `-26`). |
| Boot speed | Boots far faster than the Gen10s — after a site-wide power loss it is up before pve's NFS exports. Every pve3 network mount must therefore be an automount (§6; lesson C13). |

**eagle** — Raspberry Pi 4, `<EAGLE-IP>`, **not a cluster member**, Raspberry Pi OS 13. Uptime Kuma (Docker, port 3001) plus a Pimoroni Clipper HAT Mini (PIM717, A7683E) for SMS alerting over LTE. Monitoring outside the cluster's failure domain is deliberate. Modem control per the PIM717 schematic: **PWRKEY = BCM 6, RESET = BCM 24** (non-inverting 74LVC2G17, both active-low); `clipper-power.py` holds RESET high and pulses PWRKEY at most once. SMS path verified across a soft reboot on 12 Oct 2026. No sshd (admin via Raspberry Pi Connect; Kuma UI from any LAN browser); `unattended-upgrades`; persistent journal.

**Hardware caveats:**
- No iLO/IPMI on the Gen10s — a failed boot needs physical console access.
- pve2 was overcommitted until 11 Oct 2026 (≈30 GiB of guest limits + 10 GiB ARC on 30 GiB); fixed by the ARC cap, VM 113 downsize and swappiness change (§8).
- pve3's data pool is a single NVMe and now holds the Nextcloud HA replicas — a device failure there loses the failover copies (production on pve2 is unaffected).
- The Gen10s' single PCIe slot is consumed by the 10 GbE card.
- **No UPS.** The 20 Nov 2026 power cut took all three nodes down at once (UPS on the backlog, priority raised).

### Cluster layout

```mermaid
flowchart TB
    classDef node fill:#E8F0FE,stroke:#1A73E8,stroke-width:2px,color:#000
    classDef vm fill:#FCE8E6,stroke:#D93025,stroke-width:1px,color:#000
    classDef ct fill:#E6F4EA,stroke:#188038,stroke-width:1px,color:#000
    classDef ha fill:#FFF4E5,stroke:#E8710A,stroke-width:1px,color:#000
    classDef storage fill:#FEF7E0,stroke:#F9AB00,stroke-width:2px,color:#000
    classDef mon fill:#EDE7F6,stroke:#5E35B1,stroke-width:1px,color:#000

    subgraph Cluster["Proxmox cluster: <CLUSTER-NAME> — PVE 9.3.1 — 3 votes, quorum 2"]
      direction LR
      subgraph PVE["pve · <PVE-IP>"]
        direction TB
        T1[("tank · 4×16 TB RAIDZ1")]:::storage
        P1["101 oriel NAS · 103 iveagh Transmission<br/>106 commedagh Pi-hole · 114 shanlieve SABnzbd<br/>115 doan Sonarr · 116 errigal Radarr<br/>119 meelmore Audiobookshelf · 120 meelbeg ebooks"]:::ct
      end
      subgraph PVE2["pve2 · <PVE2-IP>"]
        direction TB
        T2[("tank · 4×4 TB RAIDZ1")]:::storage
        H2["HA: 121 bencrom Vaultwarden · 113 breifne HA OS<br/>131 nephin · 132 knockmore · 133 croaghaun"]:::ha
        P2["104 donard Pi-hole · 105 slievemore Tailscale<br/>109 knockbrinnea Mealie · 112 immich<br/>117 conavalla Prowlarr · 118 beara Seerr<br/>141 eurooffice"]:::ct
      end
      subgraph PVE3["pve3 · <PVE3-IP>"]
        direction TB
        T3[("tank · 1 TB NVMe")]:::storage
        P3["122 binnian Plex · 123 bearnagh LLM chat<br/>124 lamagan AnythingLLM · 125 chimneyrock Immich ML<br/>126 carn Paperless · 127 spelga Gitea<br/>129 pigeonrock ACME · 134 beenkeragh tunnel #2"]:::ct
        V3["VM 150 winmigrate · Windows 11<br/>VM 130 gullion · Wazuh SIEM"]:::vm
      end
      PVE <-. "corosync link0 mgmt · link1 10 GbE" .-> PVE2
      PVE2 <-. "pvesr: 131/132/133 → pve3" .-> PVE3
      PVE2 <-. "pvesr: 121/113 → pve" .-> PVE
      PVE -. "NFS: Media, Paperless, Gitea, backups" .-> PVE3
    end
    EAGLE["eagle · RPi 4 · <EAGLE-IP><br/>Uptime Kuma + LTE SMS"]:::mon
    EAGLE -. monitors .-> Cluster
    class PVE,PVE2,PVE3 node
```

### Key design decisions

- **No shared block storage.** Each node has a local pool named `tank`; the storage ID `vmstorage` spans all three nodes so replicated/HA guests have a valid target everywhere. File-level sharing to pve3 uses NFS over the 10 GbE fabric (§6).
- **Real quorum.** Three votes, quorum 2 — any single node can fail. The two-node-era QDevice on `eagle` was retired before the pve3 join.
- **HA where it earns its keep.** `pvesr` + HA for Vaultwarden (CT 121) and Home Assistant (VM 113), pve2 ⇄ pve; and for the Nextcloud stack (CT 131 app, 132 DB, 133 tunnel connector), pve2 ⇄ pve3. Everything else restarts from backup. GPU- and bind-mount-bound guests (CT 112, 122, 125, 101, 103, 120) are pinned by design.
- **Unprivileged everywhere.** Audit 11 Oct 2026 (`grep -L 'unprivileged: 1'` on all nodes, confirmed with `pct config 103 --current`): every LXC is unprivileged — CT 103 was converted earlier and the old "privileged" note was stale.
- **Publish via tunnel, administer via Tailscale.** Three Cloudflare tunnels, no router forwards; datacenter firewall restricts 8006/22 to LAN + tailnet; per-guest firewalls where a guest exposes a database or internal services.
- **DNS redundancy.** Pi-hole on pve (primary) and pve2 (secondary), with identical Local DNS on both. No local overrides for public hostnames — LAN clients use the Cloudflare path.
- **Hostname convention.** Irish mountains (Mourne, Mayo, Donegal and wider) — decouples hostname from function.
- **Monitoring outside the failure domain.** `eagle` pages over LTE even if the cluster or the broadband is down.
- **Cross-node mounts are automounts.** A consumer node must never depend on boot order relative to its file server (§6).

---

## 3. Storage

### Pools (9 Oct 2026)

| Node | Pool | Layout | Raw size | Used | Available (zfs) | Health |
|---|---|---|---|---|---|---|
| pve | `tank` | 4×16 TB RAIDZ1 | 58.2 T | 17.0 T | 25.2 T | ONLINE, last scrub 13 Sep, 0 errors |
| pve2 | `tank` | 4×4 TB RAIDZ1 | 14.5 T | 4.92 T | 5.52 T | ONLINE, last scrub 13 Sep, 0 errors |
| pve3 | `tank` | single NVMe | 928 G | 144 G | 756 G | ONLINE, last scrub 13 Sep, 0 errors |

### Storage IDs (`/etc/pve/storage.cfg`, live)

```ini
dir: local
        path /var/lib/vz
        content vztmpl,iso
        shared 0

lvmthin: local-lvm
        thinpool data
        vgname pve
        content rootdir,images

zfspool: tank
        pool tank
        content images,rootdir
        mountpoint /tank
        nodes pve

dir: iso
        path /storage/share/iso
        content iso,vztmpl
        prune-backups keep-all=1
        shared 0

zfspool: vmstorage
        pool tank
        content rootdir,images
        mountpoint /tank
        nodes pve,pve3,pve2
        sparse 1

zfspool: vmstoragelimited
        pool tank
        content images,rootdir
        mountpoint /tank
        nodes pve
        sparse 0

zfspool: tank2
        pool tank
        content images,rootdir
        nodes pve2
        sparse 0

zfspool: vmstorage2
        pool tank
        content rootdir,images
        nodes pve2
        sparse 0

dir: node1_backup
        path /tank/backups
        content backup
        nodes pve
        prune-backups keep-last=4,keep-weekly=4,keep-monthly=6,keep-yearly=1
        shared 1

dir: node2_backup
        path /tank/backups
        content backup
        nodes pve2
        prune-backups keep-last=4,keep-weekly=4,keep-monthly=6,keep-yearly=1
        shared 1

nfs: node3_backup
        export /tank/backups/pve3
        path /mnt/pve/node3_backup
        server <PVE-STOR-IP>
        content backup
        nodes pve3
        options vers=4.2
        prune-backups keep-last=4,keep-weekly=4,keep-monthly=6,keep-yearly=1
```

**Nuances:**
- `tank`, `tank2`, `vmstorage`, `vmstorage2`, `vmstoragelimited` are **storage IDs**, not pools — on every node the underlying pool is `tank`. pve2's pool was renamed from `tank2`; the legacy IDs remain and CT 104/105/109/112/117/118 still reference them. **Use `vmstorage` for anything that replicates or fails over.** A tidy-up of the legacy IDs is on the backlog (CT 112's 1 TB rootfs on `tank2` cannot replicate as is).
- `pvesm set` on a cluster-spanning ID must **list all nodes explicitly** — omitting one silently drops it.
- `local-lvm` on pve holds CT 101's rootfs — not replicable. (VM 111's disks were freed when it was destroyed.)
- `node1_backup`/`node2_backup` carry `shared 1` although they are different pools at the same path — inert with single-node scoping.
- `node3_backup` is mounted by Proxmox's storage layer (`pvestatd` retries it), not by a systemd unit — it recovered on its own after the 20 Nov power cut.

### Datasets

**pve (`tank`)**

| Dataset | Used | Purpose / policy |
|---|---|---|
| `tank/Media` | 14.7 T | Media library — Samba `Media`, NFS to pve3 (Plex), *arr import target. Replaceable: **not** off-site |
| `tank/Downloads` | 325 G | Samba `Downloads`, Transmission target |
| `tank/storage` | 469 G | General share — **restic off-site scope**; sanoid `critical`. Children: `backups` (160 G, `recordsize=1M`, compression off — CT 101 `/srv/backups`), `bencrom` (Vaultwarden data), plus `Books/`, `Audiobooks/`, `books-incoming/`, `Paperless/`, `Gitea/` directories and the family folders (`<Name>/InstantUpload` = Nextcloud phone auto-upload) |
| `tank/archive` | 195 G | Cold storage — sanoid `archive` (7d/4w/2m), local only |
| `tank/Podcasts` | 27.1 G | Audiobookshelf podcasts — sanoid `podcasts` (7d/4w) |
| `tank/replica/immich-library` | 607 G | syncoid landing for CT 112's whole rootfs from pve2 (prune-only) — matches the source; verified 11 Oct 2026. Also receives CT 112's `Update_*` snapshots and, on 1 Nov 2026, vzdump's temporary `@vzdump` (backlog) |
| `tank/replica/node2-dumps` | 103 G | dump-mirror landing for pve2's vzdumps (Sun 06:00) |
| `tank/scratch` | 8.99 G | Churn (incomplete downloads, staging) — no snapshots |
| `tank/subvol-1xx-*` | — | Rootfs for CT 103 (+ unused `disk-0`), 106, 114, 115, 116, 119, 120, 121 (HA replica) |
| `tank/vm-113-disk-*` | 44 G | pvesr replica of VM 113 |
| `/tank/backups` | — | Plain directory (not a dataset): vzdump target for pve (`node1_backup`) and pve3 (`backups/pve3`, NFS) — deliberately outside snapshot and restic scope |

**pve2 (`tank`)**

| Dataset | Used | Purpose |
|---|---|---|
| `tank/subvol-112-disk-2` | 613 G (509 G refer) | Immich — CT 112 rootfs incl. library `/opt/immich/upload` (~50 G) and the photo-sync copy `/mnt/storage` (~459 G). sanoid `critical`, syncoid → pve, restic off-site; **both paths excluded from vzdump** (1 Nov 2026) |
| `tank/subvol-131-disk-1` | 41.5 G | Nextcloud data (`recordsize=1M`) — pvesr → pve3, restic off-site, vzdump-excluded |
| `tank/subvol-132-disk-1` | 0.5 G | MariaDB data (`recordsize=16K`) — pvesr → pve3 |
| `tank/nextcloud-dbdump` | 30 M | Nightly `mariadb-dump` (zstd, compression off at ZFS level) — restic off-site |
| `tank/replica/storage` | 310 G | syncoid landing for pve `tank/storage` (prune-only); last snapshot change 02:30 nightly |
| `/tank/replica/node1-dumps` | 419 G | Plain directory (inside `tank/replica`): dump-mirror landing for pve's vzdumps |
| `tank/replica/node3-dumps` | ~501 G | Dataset (`recordsize=1M`, compression off), added 11 Oct 2026: dump-mirror landing for pve3's vzdumps (from pve `/tank/backups/pve3/dump/`) |
| `tank/subvol-1xx/13x/141-*` | — | Rootfs for CT 104, 105, 109, 117, 118, 121, 131, 132, 133, 141 |
| `tank/vm-113-disk-*` | 44 G | VM 113 (production) |

**pve3 (`tank`)** — rootfs subvols for CT 122–127, 129, 134; VM 130 disk (`vm-130-disk-0` 120 G); pvesr replicas of CT 131/132/133 (`subvol-131-disk-1` 42.7 G etc.); VM 150 zvols (`vm-150-disk-0` EFI, `-1` TPM, `-4` 250 G system).

### Data protection

| Layer | Scope | Schedule |
|---|---|---|
| **vzdump** (snapshot, zstd, `notification-system`, `repeat-missed 1`, job retention `keep-last=4,keep-monthly=6,keep-yearly=1`) | pve → `node1_backup`: 101, 103, 106, 114, 115, 116, 119, 120, 121, 141 | **Sat 01:00** |
| | pve2 → `node2_backup` (job `backup-19e2b7d3-1f4d`): 104, 105, 109, 112, 113, 117, 118, 121, 131, 132, 133, 141 — **`exclude-path /opt/immich/upload/?*`, `exclude-path /mnt/storage/?*`** (1 Nov 2026) | **Sun 01:00** |
| | pve3 → `node3_backup` (NFS → pve): 122, 123, 124, 125, 126, 127, 129, 130 (VM, Wazuh), 150 | **Mon 01:00** |
| **pvesr** | 121, 113: pve2 → pve (*/5) · 131, 132: pve2 → pve3 (*/5) · 133: pve2 → pve3 (*/15) | continuous |
| **sanoid** | pve: `tank/storage`, `tank/subvol-121-disk-1` (critical 14d/8w/6m/1y), `tank/archive`, `tank/Podcasts`; replica stanza `tank/replica/immich-library` prune-only · pve2: `tank/subvol-112-disk-2` (critical); `tank/replica/storage` prune-only | every 15 min (timer) |
| **syncoid** (`--no-sync-snap`) | pve2 pulls `root@pve:tank/storage` → `tank/replica/storage` · pve pulls Immich → `tank/replica/immich-library` | ~02:05 nightly |
| **dump-mirror** (rsync over the fabric; Kuma push per run) | pve2 pulls pve `dump/` → `/tank/replica/node1-dumps` and pve3 `pve3/dump/` → `tank/replica/node3-dumps` · pve pulls pve2 `dump/` → `tank/replica/node2-dumps` | pve2 Sat + Mon 06:00 · pve Sun 06:00 |
| **Nextcloud DB dump** | `mariadb-dump --single-transaction` from CT 132 → `/tank/nextcloud-dbdump` on pve2, 7 days local | 02:45 nightly |
| **restic → Hetzner Storage Box BX11** (per-node repos, SFTP :23, retention 7d/4w/6m/1y, 2 % read-data check) | pve: `tank/storage` · pve2: Immich (`subvol-112-disk-2`, thumbs/encoded-video excluded) **and** Nextcloud (`subvol-131-disk-1` previews excluded + `tank/nextcloud-dbdump`, separate snapshot group, tag `nextcloud`) | ~03:00 nightly |

Notes:
- **CT 112 vzdump (1 Nov 2026).** CT 112 used to account for 501 GB and 4 h 36 m of the pve2 job (01:00–06:13), overlapping the 02:45 DB dump and restic and stalling CT 132's commits (up to 86.7 s). With the two exclusions its archive is ~6 GB (test: 6.13 GB, 44 min; Immich's Postgres and `.env` still present). A vzdump restore of CT 112 now brings back **empty** `upload/` and `/mnt/storage` — restore those from `tank/replica/immich-library` on pve or restic (`backup-restore-runbook.md`).
- **restic duplication.** pve2's restic of `subvol-112-disk-2` also uploads the `/mnt/storage` photo copy, which `restic-pve` already holds as `tank/storage` — exclusion on the backlog. A stale `/tank2/subvol-112-disk-2` backup line also exists (backlog).
- **Node-scoped jobs skip guests that are elsewhere.** CT 121 and 141 are listed in both Gen10 jobs for this reason. The Nextcloud CTs are only in the pve2 job — while failed over to pve3 they are not vzdumped (restic and pvesr still cover the data).
- **Bind-mount guests** (101, 103, 114, 115, 116, 119, 120, 122) back up rootfs only; their data is covered by the pve-side dataset policy. They also cannot be `pct snapshot`-ed — use `zfs snapshot` on the dataset.
- **Deliberately not off-site:** `tank/Media`, `tank/Downloads` (~15 T replaceable media). pve3's vzdumps land on pve's pool and are not restic'd; since 11 Oct 2026 they are mirrored to pve2 (`tank/replica/node3-dumps`), so every node's dumps exist on two pools.
- **Application consistency:** VM 150 vzdumps drive Windows VSS through the guest agent; VM 113 via its agent; MariaDB is additionally protected by the logical dump.
- CT 134 is excluded from backup by design (stateless connector; rebuild in minutes — `nextcloud-INTERNAL.md` §3.5).

---

## 4. Compute inventory

All data from `pct config` / `qm config` on 9 Oct 2026, updated for changes through 23 Nov 2026.

### Virtual machines

#### VM 113 — breifne (Home Assistant OS) — pve2, HA

| Property | Value |
|---|---|
| Type | KVM — Home Assistant OS (HA Core **2026.12.0**, 4 Dec 2026) |
| BIOS / machine / CPU | OVMF / default / `x86-64-v2-AES`, 2 cores |
| RAM | **4096 MB, balloon 2048** (was 8192 — reduced 11 Oct; ~1.5 GB used) |
| Disks | `vmstorage:vm-113-disk-1` 32 G (discard, iothread), EFI `vmstorage:vm-113-disk-0` |
| NIC | virtio `<MAC>`, `vmbr0`, firewall=1 · IP **<HOMEASSISTANT-IP>** (`<LOCAL-DOMAIN>`; was .207 — same MAC, confirmed 4 Dec 2026) |
| HA | Node-affinity rule `aff-hass` (pve:1, pve2:2 — prefers pve2), `failback 0`; pvesr → pve */5 |

#### VM 150 — winmigrate (Windows 11) — pve3

| Property | Value |
|---|---|
| Machine / BIOS | `pc-q35-11.0+pve1` / OVMF (`efidisk0 vmstorage:vm-150-disk-0`, 2023 MS certs, pre-enrolled keys) · TPM 2.0 `vm-150-disk-1` |
| CPU / RAM | `host`, 4 cores × 2 sockets / **8192 MB**, balloon 4096 (was 16384 — cut 11 Oct 2026; applied via `qm reboot`) |
| Disk | `scsi0 vmstorage:vm-150-disk-4` 250 G (discard, iothread, ssd) · boot `ide0` |
| GPU | **`hostpci0: 0000:00:02,x-vga=1`** — pve3 iGPU passed through (new since v2.1) |
| NIC | virtio `<MAC>`, `vmbr0` · <WINMIGRATE-IP> (Pi-hole `<LOCAL-DOMAIN>`) |
| Agent | enabled, `fstrim_cloned_disks=1` (VSS-consistent vzdump) |
| Activation | Windows 11 Enterprise — **activated** (confirmed 11 Oct 2026) |

History: P2V of the physical workstation; the 1.82 TB `dd` clone would not boot (Riot Vanguard `vgk.sys` + WDAC policies), so Windows was clean-installed on a 250 G zvol. The clone has been destroyed.

#### VM 130 — gullion (Wazuh SIEM) — pve3

| Property | Value |
|---|---|
| Built | 11 Oct 2026 — replaced test CT 130 (fitness app, destroyed with `--purge`) |
| OS | Ubuntu 24.04.5 LTS (Wazuh 4.14 central components support Ubuntu/RHEL, not Debian; a VM avoids host-level `vm.max_map_count` tuning an LXC would need) |
| Machine / CPU / RAM | q35, SeaBIOS / `host`, 4 cores / 8192 MB, **balloon 0** (OpenSearch heap must not be reclaimed) |
| Disk | `scsi0 vmstorage:vm-130-disk-0` 120 G (discard, iothread, ssd), ext4 |
| NIC | virtio `<MAC>`, `vmbr0`, firewall=1 · <SIEM-IP> static (`enp6s18`) |
| Agent | enabled, `fstrim_cloned_disks=1` · `onboot 1`, `startup order=7` |
| Wazuh | 4.14.8-1 all-in-one via `wazuh-install.sh -a`: manager, indexer, dashboard, filebeat — all `apt-mark hold`. Indexer 9200/9300 on 127.0.0.1; API 55000 blocked by guest firewall; dashboard https://<SIEM-IP> (self-signed) |
| Credentials | Dashboard `admin` password in Vaultwarden; full generated set in `/root/wazuh-install-files.tar` (600 root) |
| Agents | **30 + manager (31 Active, 1 Nov 2026).** 001 pve · 002 pve2 · 003 pve3 · 004 eagle · 005 <WORKSTATION> · 006 CT121 bencrom · 007 CT131 nephin · 008 CT133 croaghaun · 009 CT112 immich · 010 CT134 beenkeragh · 011 CT101 oriel (Phase 2); 012–029 Phase 3: CT 106, 114, 115, 116, 119, 120, 104, 105, 109, 117, 118, 141, 123, 124, 125, 126, 127, 129; CT 122 binnian enrolled 1 Nov 2026 (no Plex OOM since 13 Oct). All 4.14.8-1 held (<WORKSTATION>: repo disabled). Enrolled from the host with `pct exec`, secret from a root-only file, then shredded. Excluded: CT 132 (2 GiB, swap 0), CT 103 (retiring) |
| Agent groups | `default` (all) · `proxmox-nodes` (001–003): FIM realtime + diffs on `/etc/network`, `/etc/kernel`, `/etc/default`, `/etc/modprobe.d`, `/etc/sysctl.d`, `/etc/cron.d`; whodata on `/etc/ssh` (host-key `nodiff`); realtime no-diff root crontabs; scheduled no-diff `/etc/pve` (pmxcfs ignores); `localfile` audit `/var/log/audit/audit.log`. Backup `agent.conf.bak-20261012` |
| Local rules | 100110, 100120–100123 (18 Oct); **100200** (PAM root sessions on the nodes → 0) and **100201** (rootcheck `/dev/.lxc-boot-id` → 0) added 1 Nov 2026; **100130** (rootcheck any `File '/dev/.lxc…` → 0) added 23 Nov 2026 — `wazuh-INTERNAL.md` §10.6–10.7 |
| Email | Postfix null-client (loopback-only) → `[<SMTP-SERVER>]:465` TLS wrapper, SASL `/etc/postfix/sasl_passwd` (600 root; dedicated app password in Vaultwarden). `ossec.conf`: level ≥12 → `<ALERT-ADDRESS>`, from `<FROM-ADDRESS>`, 12/h cap. Backup `ossec.conf.bak-20261012` |
| Capacity | 12 Oct with 30 agents: 5 GiB available, swap unused, indexer `java` 1.6 GiB RSS. PVE's ~100 % graph = page cache (balloon 0) |
| Monitored by | Uptime Kuma `SIEM (gullion)` |
| Hardening | Enrolment password required (`authd.pass`, Bitwarden "Wazuh enrolment password"); ISM policy `wazuh-alerts-90d` deletes alert indices at 90 days |
| Guest firewall | `130.fw`: DROP default; 1514/1515, 443, 22, ICMP from <LAN-NET>/24 |

#### VM 111 — mweelrea (Nextcloud appliance) — **DESTROYED (Oct 2026)**

Retired 9 Oct 2026 at the Nextcloud cut-over, destroyed after the 23 Oct soak with its snapshot `pre-cutover-20261009`; removed from the Saturday vzdump job, `local-lvm` disks freed, certbot Cloudflare API token revoked. Replaced by CT 131–134 (below and `nextcloud-INTERNAL.md`). The `<LOCAL-DOMAIN>` (.40) Pi-hole record is stale — removal on the backlog.

### LXC containers — summary

All unprivileged unless stated. OS from `/etc/os-release` inside each guest.

| CT | Name | Node | Service | IP | Cores / RAM / swap | OS | Notes |
|---|---|---|---|---|---|---|---|
| 101 | oriel | pve | NAS / Samba | .32 | 2 / 2048 / 512 | Debian 12 | rootfs `local-lvm` 8 G; 6 bind mounts (§6); order=1 |
| 103 | iveagh | pve | Transmission | .34 | 1 / 256 / 256 | Debian 12 | unprivileged (verified 11 Oct); `unused0`; **retirement candidate**; order=8 |
| 106 | commedagh | pve | Pi-hole primary | .10 | 2 / 512 / 256 | Debian 12 | order=1 |
| 114 | shanlieve | pve | SABnzbd :7777 | .35 | 1 / 1024 / 512 | Debian 13 | mounts Media, scratch, books-incoming; VPN Fusion egress |
| 115 | doan | pve | Sonarr :8989 | .36 | 1 / 1024 / 512 | Debian 13 | mounts Media |
| 116 | errigal | pve | Radarr :7878 | .37 | 2 / 1024 / 512 | Debian 13 | mounts Media; rootfs 85 % full (3.4 of 4 G) — watch |
| 119 | meelmore | pve | Audiobookshelf :13378 | .31 | 2 / 2048 / 512 | Debian 13 | mounts Audiobooks, Podcasts; Tailscale in CT |
| 120 | meelbeg | pve | Calibre-Web NextGen :8083 + Shelfmark :8084 | .29 | 2 / 4096 / 512 | Debian 13 | Docker LXC; full detail below |
| 104 | donard | pve2 | Pi-hole secondary | .11 | 2 / 512 / 256 | Debian 12 | `vmstorage2` |
| 105 | slievemore | pve2 | Tailscale exit node + subnet router | **.22** | 1 / 512 / 256 | Debian 13 | `vmstorage2`; TUN |
| 109 | knockbrinnea | pve2 | Mealie :9925 | .23 | 2 / 1024 / 1024 | Ubuntu 24.04 | `vmstorage2`; Docker; nginx and certbot (dead apex cert, expired Jun 2026) disabled 18 Oct; **rsyslog purged 1 Nov** |
| 112 | immich | pve2 | Immich :2283 + `<CLUSTER-NAME>-immich` connector | **.21** static (18 Oct; was DHCP .108) | 4 / 6144 / 6144 | Debian 13 | rootfs 1000 G on `tank2`; APU iGPU `card1`/`renderD128`; ML on CT 125; library + `/mnt/storage` excluded from vzdump |
| 117 | conavalla | pve2 | Prowlarr :9696 | .38 | 1 / 1024 / 512 | Debian 13 | |
| 118 | beara | pve2 | Seerr :5055 | .39 | 2 / 2048 / 512 | Debian 13 | Tailscale in CT |
| 121 | bencrom | pve2 | Vaultwarden + `<CLUSTER-NAME>-vault` connector | .42 | 1 / 1024 / 512 | Debian 13 | **HA**; data `mp0 vmstorage:subvol-121-disk-1` 6 G |
| 131 | nephin | pve2 | Nextcloud 35 app (nginx, PHP-FPM 8.4, Redis) | .48 | 4 / 4096 / 1024 | Debian 13 | **HA**; `mp0` 150 G → `/var/www/nextcloud-data`; guest firewall |
| 132 | knockmore | pve2 | MariaDB 11.8 | .49 | 2 / 2048 / **0** | Debian 13 | **HA**; `mp0` 20 G → `/var/lib/mysql`; guest firewall |
| 133 | croaghaun | pve2 | `<CLUSTER-NAME>-cloud` connector #1 | .12 | 1 / 256 / 256 | Debian 13 | **HA** |
| 141 | eurooffice | pve2 | Euro-Office DocumentServer 9.3.1 | .41 | 4 / 4096 / 512 | Debian 12 | guest firewall (since 11 Oct); PostgreSQL `ds` password rotated 1 Nov |
| 122 | binnian | pve3 | Plex :32400 | .33 | 4 / 4096 / 4096 | Debian 12 | Arc A310; NFS media; Wazuh agent since 1 Nov; full detail below |
| 123 | bearnagh | pve3 | Hybrid LLM chat server :8765 (`qwen3.8:27b` on <WORKSTATION>; read-only HA tools) | .13 | 2 / 1024 / 512 | Debian 13 | `mp0: /mnt/storage-oriel,mp=/mnt/storage,ro=1` (host CIFS automount of `oriel` `storage`) |
| 124 | lamagan | pve3 | AnythingLLM :3001 (`qwen3.8:27b`) | .14 | 2 / 4096 / 1024 | Debian 13 | Docker; qwen3-embedding:0.6b; `mp0: /mnt/storage-oriel,mp=/mnt/storage,ro=1` |
| 125 | chimneyrock | pve3 | Immich ML :3003 (OpenVINO) | .15 | 4 / 8192 / 2048 | Debian 13 | `dev0 /dev/dri/renderD129` (A310) |
| 126 | carn | pve3 | Paperless-ngx :8000 | .16 | 4 / 4096 / 512 | Debian 13 | NFS automount `/mnt/paperless` (`PAPERLESS_CONSUMPTION_DIR=/mnt/paperless/consume`, `PAPERLESS_MEDIA_ROOT=/mnt/paperless/media`; data dir local `/opt/paperless_data/data`); Tailscale in CT; `PAPERLESS_URL=http://<LOCAL-DOMAIN>:8000` (31 Oct); Kuma HTTP monitor (23 Nov) |
| 127 | spelga | pve3 | Gitea :3000 | .17 | 2 / 2048 / 512 | Debian 13 | NFS automount `/mnt/gitea-repos` (repos + LFS); Kuma HTTP monitor (23 Nov) |
| 129 | pigeonrock | pve3 | ACME certificate issuer | .19 | 1 / 512 / 256 | Debian 13 | resolver 1.1.1.1 (not Pi-hole); certs pulled over SSH as `certpull` by CT 106, CT 104 and CT 121 (`authorized_keys`: `command="/usr/local/bin/cert-serve",restrict,from="<consumer IP>"`) |
| 134 | beenkeragh | pve3 | `<CLUSTER-NAME>-cloud` connector #2 | .18 | 1 / 256 / 256 | Debian 13 | pinned, not HA, not backed up |

Retired since v2.1: **CT 102** `slemish` (old Plex) destroyed; **VM 111** destroyed (above).

### Nextcloud stack (CT 131–134) — summary

Rebuilt 8–9 Oct 2026 from VM 111. App (131) and DB (132) are kept together by the HA rule `nextcloud-together`; `nextcloud-nodes` allows pve2 and pve3 with equal weight (PVE 9 forbids positive resource-affinity combined with prioritised node-affinity). Two tunnel connectors on different nodes keep `nextcloud.`/the document-server hostname reachable through a node failure. External Storage = SMB to CT 101 (requires `php-smbclient`). Full detail: **`nextcloud-INTERNAL.md`**.

### CT 122 — binnian (Plex) — pve3

| Property | Value |
|---|---|
| Rootfs | `vmstorage:subvol-122-disk-0` 28 G (transcode temp lands here deliberately) |
| Media | `mp0: /mnt/media,mp=/mnt/media,replicate=0` — bind of the pve3 host NFS **automount** of pve `/tank/Media` (§6) |
| GPU | `dev0: /dev/dri/card1,gid=44` · `dev1: /dev/dri/renderD129,gid=44` — the **Arc A310**. ⚠ Card numbering changed: v2.1 recorded `card2`; with the iGPU now bound to VM 150 (vfio) the A310's card node enumerates as `card1`. The **render node `renderD129` is the reliable identifier** — always confirm with `ls -l /dev/dri/by-path` before editing. `gid=` maps into the **guest's** group table (44 = `video`). |
| Features | `nesting=1` (systemd 252) |
| Network | `<MAC>`, <PLEX-IP>, firewall=1 (no rule file) · order=2 |
| Plex | Hardware acceleration on, pinned to Intel DG2 [Arc A310]; HDR tone mapping enabled — compute offload still unverified (`intel-opencl-icd` 22.43 caveat) |
| Boot hygiene | `systemd-networkd-wait-online` disabled; `sys-kernel-config.mount` masked; `libusb_init failed` is tuner-probe noise; `en_US.UTF-8` not generated (locale warnings on `pct exec`, cosmetic) |
| HA | **None by design** — GPU and host NFS mount exist only on pve3 |

### CT 120 — meelbeg (ebook stack) — pve

Community-Scripts Docker LXC running compose project `books-stack` at `/opt/books-stack`: **Calibre-Web NextGen** (`ghcr.io/new-usemame/calibre-web-nextgen`, service key still `calibre-web-automated`, container `cwa`, :8083) and **Shelfmark** (`ghcr.io/calibrain/shelfmark`, :8084), both `PUID/PGID=1000`, images pinned by digest (NextGen re-pin outstanding).

| Property | Value |
|---|---|
| Rootfs | `vmstorage:subvol-120-disk-0` 15 G · `keyctl=1,nesting=1` · TUN entry for a future Tailscale join |
| Mounts | `mp0 /tank/storage/Books→/mnt/books` · `mp1 /tank/storage/Audiobooks→/mnt/audiobooks` · `mp2 /tank/storage/books-incoming→/mnt/books-incoming` |
| Network | `<MAC>`, <MEELBEG-IP>, DNS both Pi-holes |

Operational rules (from the August 2026 rebuild — detail in §9): container path `/calibre-library` = `/mnt/books/library`; ownership must be container uid 1000 (host 101000) throughout the tree, and NextGen re-chowns its volumes on start; auto-send to eReader is per-user (`user.auto_send_enabled`) and fires only on ingest; one format per title on ingest; ComicVine and bol.com metadata providers disabled; `fetch-news` timer masked (dormant scripts remain); Shelfmark/CWA share `/mnt/books/ingest` — in-flight download race on the backlog.

### Other per-guest notes

- **CT 101 oriel** — mounts: `/tank/scratch→/mnt/scratch`, `/tank/Media→/mnt/media`, `/tank/Downloads→/mnt/downloads`, `/tank/storage→/mnt/storage`, `/tank/archive→/mnt/archive`, `/tank/storage/backups→/srv/backups`. Listens on 139/445, rpcbind 111 and Cockpit-style 9090. Rootfs on `local-lvm` (move to `vmstorage` on a future pass).
- **CT 112 immich** — static `<TAILSCALE-IP>` since 18 Oct 2026 (Pi-hole `<LOCAL-DOMAIN>`; tunnel route is `localhost:2283`, unaffected). **`nextcloud-photo-sync.timer`** (hourly, `/usr/local/bin/nextcloud-photo-sync.sh`) rsync-pulls `oriel:<Name>/InstantUpload/` for Clare, a family member, Lauren, `<MAINTAINER>`, Ryan into `/mnt/storage/<Name>/InstantUpload/` (plain directories in the rootfs, ~459 G — not a mount) with key `/root/.ssh/id_nas_sync`; on `oriel` the key is `from="<TAILSCALE-IP>",restrict,command="/bin/rrsync -ro /mnt/storage"` (read-only, no shell) so source paths are **relative** to `/mnt/storage`. Each family member has an Immich **external library** on their `/mnt/storage/<Name>/InstantUpload` path. Phones upload only through Nextcloud (decided 1 Nov 2026); Immich mobile backup unused. Backups `*.bak-20261018`. Immich native LXC; `IMMICH_MEDIA_LOCATION=/opt/immich/upload` (`/opt/immich/.env`); `dev0 /dev/dri/card1 gid=44`, `dev1 /dev/dri/renderD128 gid=104` (gids valid for *this* guest); runs its own cloudflared for `photos.<DOMAIN>`; ML offloaded to CT 125 on pve3. Design option on the backlog: replace the copy with a read-only NFS mount from pve.
- **CT 127 spelga / CT 126 carn** — both fail **closed** when their network mount is missing: the bare mount point on pve3 is root-owned, so Gitea exits (`mkdir /mnt/gitea-repos/lfs: permission denied`) and Paperless's webserver and consumer fail rather than writing into the local directory (verified 23 Nov 2026 — both mount points empty after ~70 h unmounted).
- **CT 141 eurooffice** — moved to pve2; RabbitMQ/epmd/docservice listen on all interfaces inside the CT, hence the guest firewall (§7).

### Boot order

| Node | Order |
|---|---|
| pve | 1: CT 106 (up 30 s) → 2: CT 101 (up 30 s) → 3: CT 114 → 4: CT 115 → 5: CT 116 → 6: CT 119 → 7: CT 120 → 8: CT 103 — set 11 Oct 2026. HA guests that may run here (CT 121, VM 113) ignore `startup` |
| pve2 | 1: CT 104 (up 30 s) → 2: CT 105 (up 15 s) → 3: CT 141 → 4: CT 112 (up 30 s) → 5: CT 117 → 6: CT 118 → 7: CT 109 — set 11 Oct 2026. HA resources (VM 113, CT 121, 131, 132, 133) **ignore** `startup`/`onboot`; the HA manager starts them as soon as the node is quorate, in parallel with CT 104 |
| pve3 | 2: CT 122 → 4: CT 123 → 5: CT 124 → 6: CT 125 → 7: VM 130 → others default. CT 122/123/124/126/127 depend on pve (NFS) or `oriel` (CIFS) — since 23 Nov 2026 **all** of those host mounts are automounts, so the guests start regardless and the mount happens on first access once the server is up |

### Migration constraints

Must **not** be migrated: CT 122 and CT 125 (A310 render node + pve3 NFS/automounts), CT 112 (pve2 APU), VM 150 (pve3 iGPU passthrough). Bind-mount guests (101, 103, 114, 115, 116, 119, 120) are pinned to pve by `/tank` paths. HA guests move only via `ha-manager` (respect affinity rules).

---

## 5. Networking

### Networks

| Network | Subnet | Medium | Purpose |
|---|---|---|---|
| Management / services | the LAN range | 1 GbE, `vmbr0` per node (single bridge port each) | Guests, web UIs, SSH, corosync **link0** |
| Storage fabric | `<STORAGE-NET>/24` | 10 GbE, **MTU 9000 verified on all three nodes**, unmanaged switch, **non-routed** | NFS, migration and pvesr replication (`datacenter.cfg` `migration: type=insecure,network=<STORAGE-NET>/24`), corosync **link1** |
| Tailscale | `100.64.0.0/10` | WireGuard mesh | Admin; pve host is a node (`<TAILNET-IP>`); CT 105 is the exit node / subnet router; CTs 118, 119, 126 are also tailnet members |

Node FQDN domain: `derrymore.local`. Gateway: `<GATEWAY-IP>` (ASUS ZenWiFi BQ16; Surfshark VPN Fusion per-device route for CT 114).

### Node interfaces (verified 9 Oct 2026)

| Node | `vmbr0` (bridge port) | Storage |
|---|---|---|
| pve | <PVE-IP> (`enp3s0f1`) | <PVE-STOR-IP> (`ens2`) |
| pve2 | <PVE2-IP> (`enp3s0f1`) | <PVE2-STOR-IP> (`ens2`) |
| pve3 | <PVE3-IP> (`nic0`) | <PVE3-STOR-IP> (`nic1`) |

The long-standing v1.3 warning about pve's `vmbr0` having two un-bonded ports is **resolved** — the bridge now has a single port.

### Cluster network

`corosync.conf` config_version 6: three nodes, `ring0_addr` on <LAN-NET>/24, `ring1_addr` on <STORAGE-NET>/24, `link_mode: passive`, `secauth: on`, `ip_version: ipv4-6`. `pvecm status`: Expected 3, Total 3, Quorum 2, Quorate.

### IP plan (<LAN-NET>/24)

| IP | Host | | IP | Host |
|---|---|---|---|---|
| .1 | Gateway (BQ16) | | .32 | CT 101 oriel |
| .10 | CT 106 commedagh (Pi-hole pri) | | .33 | CT 122 binnian (Plex) |
| .11 | CT 104 donard (Pi-hole sec) | | .34 | CT 103 iveagh |
| .12 | CT 133 croaghaun (tunnel #1) | | .35 | CT 114 shanlieve |
| .13 | CT 123 bearnagh | | .36 | CT 115 doan |
| .14 | CT 124 lamagan | | .37 | CT 116 errigal |
| .15 | CT 125 chimneyrock | | .38 | CT 117 conavalla |
| .16 | CT 126 carn | | .39 | CT 118 beara |
| .17 | CT 127 spelga | | .40 | *(free — VM 111 destroyed)* |
| .18 | CT 134 beenkeragh (tunnel #2) | | .41 | CT 141 eurooffice |
| .19 | CT 129 pigeonrock | | .42 | CT 121 bencrom (Vaultwarden) |
| .20 | pve2 | | .44 | VM 130 gullion (Wazuh) |
| .21 | CT 112 immich | | .47 | VM 150 winmigrate |
| .22 | CT 105 slievemore | | .45 / .46 | `<WORKSTATION>` wired / Wi-Fi |
| .23 | CT 109 knockbrinnea | | .48 | CT 131 nephin |
| .25 | pve3 | | .49 | CT 132 knockmore |
| .29 | CT 120 meelbeg | | .50 | eagle |
| .30 | pve | | .52 | VM 113 breifne (Home Assistant; was .207) |
| | | | .108 | *(free — CT 112 moved to .21)* |
| .31 | CT 119 meelmore | | .142 / .143 | `<MAINTAINER>`'s phone (DHCP) |
| | | | .207 | *(free — VM 113 now .52)* |
| | | | .220–.229 | Tuya Local smart plugs (Home Assistant) |

`<WORKSTATION>` (Fedora workstation, RX 7900 XTX, Ollama only): `enp5s0` .45, `wlp4s0` .46, Tailscale `<TAILNET-IP>`. References to `.150` in older documents are stale.

**Ollama (4 Dec 2026):** 0.40.19, `OLLAMA_HOST=<WORKSTATION-IP>:11434` (not localhost; overrides in `/etc/systemd/system/ollama.service.d/override.conf`), model `qwen3.8:27b` (Q4_K_M, 32K context, 100 % GPU). firewalld zone `FedoraWorkstation` allows 11434/tcp only from .13 (chat), .14 (AnythingLLM), .50 (eagle/Kuma), .52 (Home Assistant).

### MAC inventory

| Guest | MAC | | Guest | MAC |
|---|---|---|---|---|
| CT 101 | `<MAC>` | | CT 131 | `<MAC>` |
| CT 103 | `<MAC>` | | CT 132 | `<MAC>` |
| CT 104 | `<MAC>` | | CT 133 | `<MAC>` |
| CT 105 | `<MAC>` | | CT 134 | `<MAC>` |
| CT 106 | `<MAC>` | | CT 141 | `<MAC>` |
| CT 109 | `<MAC>` | | CT 122 | `<MAC>` |
| CT 112 | `<MAC>` | | CT 123 | `<MAC>` |
| CT 114 | `<MAC>` | | CT 124 | `<MAC>` |
| CT 115 | `<MAC>` | | CT 125 | `<MAC>` |
| CT 116 | `<MAC>` | | CT 126 | `<MAC>` |
| CT 117 | `<MAC>` | | CT 127 | `<MAC>` |
| CT 118 | `<MAC>` | | CT 129 | `<MAC>` |
| CT 119 | `<MAC>` | | VM 130 | `<MAC>` |
| CT 120 | `<MAC>` | | VM 113 | `<MAC>` |
| CT 121 | `<MAC>` | | VM 150 | `<MAC>` |

When changing a NIC option with `pct set … -net0`, always restate `hwaddr=` or Proxmox generates a new MAC.

### WAN edge and public ingress

- **No inbound port-forwards** on the BQ16 (WAN 80/443 → VM 111 removed; 8006 removed June 2026). WAN IP is residential/dynamic — irrelevant to tunnels.
- **Cloudflare tunnels** (dashboard-managed, token-file connectors; routes always point at LAN IPs, never `localhost`):

| Tunnel | Connector(s) | Published hostnames |
|---|---|---|
| `<CLUSTER-NAME>-cloud` | CT 133 (pve2, HA) + CT 134 (pve3) | `<DOMAIN>` → `http://<NEPHIN-IP>:80` · the document-server hostname → `http://<EUROOFFICE-IP>:80` |
| `<CLUSTER-NAME>-immich` | inside CT 112 | `photos.<DOMAIN>` |
| `<CLUSTER-NAME>-vault` | inside CT 121 | `<DOMAIN>` (Cloudflare Access, YubiKey) |

- **DNS:** Pi-hole pair; `misc.dnsmasq_lines` = `local=/<LOCAL-DOMAIN>/` only (`local=/phobos.local/` and the 31 `*.phobos.local` Local DNS records removed 31 Oct 2026 after a 14-day query-log check; Tailscale search domain removed the same day). `dns.hosts` holds **37** `IP <LOCAL-DOMAIN> name` entries on each Pi-hole. **No overrides for `*<DOMAIN>`** (removed 9 Oct 2026).

---

## 6. SMB / NFS / NAS layer

### Samba (CT 101 oriel)

Shares `Media` (`/mnt/media`), `Downloads` (`/mnt/downloads`) and `storage` (`/mnt/storage`), `valid users = @doctor doctor`, plus the `family` share tree used by Nextcloud External Storage (service account `ncsvc`; see `nextcloud-family-storage-INTERNAL.md`) and `/srv/backups`. Global: standalone server, `map to guest = Bad User`, `unix password sync = yes`.

### Unprivileged UID mapping — the rule that keeps biting

An unprivileged container's uid N is host uid 100000+N. `doctor` (uid 1000 in CT 101) is host **101000**; Nextcloud's `www-data` (33) is host **100033**. Files owned by host root or by an unmapped uid appear as `nobody:nogroup` inside and are unwritable.

```bash
# host form                          # in-container form (preferred when inside)
chown -R 101000:101000 /tank/<path>  chown -R 1000:1000 /mnt/<path>
```

Corollaries: correct ownership on a mount **root** proves nothing about the tree beneath it — always `ls -ln` the contents; `docker exec` without `-u` runs as root and will report a write test as successful where the service fails; with Proxmox-managed mount points (`mp0: vmstorage:…`) the shift is handled for you, which is why the Nextcloud data volume uses one rather than a bind mount.

### Fedora client CIFS mounts

`cifs` with `credentials=/etc/samba/.creds` (literal spaces, no escaping), `uid=1000,gid=1000,vers=3.0,nounix,noserverino,nobrl,_netdev,x-systemd.automount`; `mount.cifs` setuid for user mounts. Rationale per option unchanged from v1.3 (`nounix` and `noserverino` matter on ZFS; `nobrl` for large files).

### pve3 network mounts (NFS over the fabric from pve, CIFS from `oriel`)

Server: `nfs-kernel-server` on pve; exports limited to pve3's fabric address `<PVE3-STOR-IP>`. Mount owners **as of 23 Nov 2026** (before then only `/mnt/media` was an automount — §9):

| Source | pve3 mount | Consumer | Mount owner |
|---|---|---|---|
| NFS pve `/tank/Media` | `/mnt/media` | CT 122 Plex (bind) | `mnt-media.automount` → `mnt-media.mount` |
| NFS pve `/tank/storage/Paperless` | `/mnt/paperless` | CT 126 Paperless (bind) | **`mnt-paperless.automount`** (`/etc/systemd/system`, `TimeoutIdleSec=0`, enabled 23 Nov) → `mnt-paperless.mount` (`[Install]` disabled) |
| NFS pve `/tank/storage/Gitea` | `/mnt/gitea-repos` | CT 127 Gitea (bind) | **`mnt-gitea\x2drepos.automount`** (same pattern, enabled 23 Nov) → `mnt-gitea\x2drepos.mount` (disabled) |
| NFS pve `/tank/backups/pve3` | `/mnt/pve/node3_backup` | `node3_backup` storage | Proxmox storage layer (`pvestatd` re-mounts) |
| **CIFS** `//<NAS-IP>/storage` (`oriel`), read-only | `/mnt/storage-oriel` | CT 123/124 (`mp=/mnt/storage,ro=1`) — LLM RAG source | **`/etc/fstab`** line with `x-systemd.automount,x-systemd.idle-timeout=0` (23 Nov; backup `/etc/fstab.bak-20261123`) → generator units in `/run/systemd/generator/`. Options: `credentials=/root/.smbcreds-oriel,ro,uid=100000,gid=100000,file_mode=0644,dir_mode=0755,vers=3.0,_netdev,nofail`. Over the **management LAN** (SMB), not the fabric |

NFS mount units: `What=<PVE-STOR-IP>:/tank/storage/<x>`, `Options=nfsvers=4.2,hard,proto=tcp,noatime,_netdev`, `After=/Wants=network-online.target`.

Squash model: `/tank/Media` uses `all_squash,anonuid=101000,anongid=101000` so Plex can read and delete regardless of in-container uid/modes; `/tank/backups/pve3` uses `no_root_squash` because vzdump writes as root. Capture `exportfs -v` on pve for the Paperless/Gitea/storage exports at the next pass (backlog).

**Client design rule — automount only.** No pve3 network mount is started by the boot target: each has an `.automount` (`TimeoutIdleSec=0` / `x-systemd.idle-timeout=0`, so it never unmounts once mounted) and its `.mount` has no active `[Install]`. pve3 then boots cleanly with pve or `oriel` down; the first access blocks until the server answers and **retries on every later access**. A plain `.mount` started at boot gives up after 90 s (`Mounting timed out`) and is never retried — that is what happened on 20 Nov 2026. Containers hold no NFS/CIFS client or credentials — they receive bind mounts. After a host mount (re)appears, **reboot the consumer CT**: a running container's bind mount does not pick up a filesystem mounted underneath it later. Unit names containing `\x2d` must be **single-quoted** in every command (shell strips the backslash otherwise). A `generated` unit comes from `/etc/fstab` — change it there, not with `systemctl disable`.

Status check:

```bash
systemctl list-units --all --no-pager -t mount,automount | grep -E 'mnt-|node3'
findmnt -no SOURCE,FSTYPE /mnt/gitea-repos /mnt/paperless /mnt/storage-oriel /mnt/media
```

The same pattern (pve → pve2, read-only) is the design option for giving CT 112 the family folders without a copy.

---

## 7. Security & remote access

### Exposure summary

| Surface | State |
|---|---|
| Router forwards | **None** |
| Public services | Cloudflare Tunnel only (§5); Vaultwarden behind Cloudflare Access (YubiKey) |
| Nextcloud edge | No Access app (sync clients cannot pass an interstitial). Cloudflare WAF custom rules: `.php` allow-list block, scanner paths, managed challenge for non-GB/IE browser logins; login POST rate limit. **Bot Fight Mode off** (zone-wide; breaks app clients). Web updater blocked by design — `occ` upgrades only. Scanner-path rule merged 1 Nov 2026: host-scoped, excludes `/remote.php/`, blocks `/wp-*`, nested `wp-includes`/`wp-admin`, `wlwmanifest.xml`, `xmlrpc.php`, `/.env*`, `/.git*`, `/phpmyadmin*`, `/cgi-bin*`, `/magento*` (tested 403; status/login 200; DAV 401) |
| Admin plane | Tailscale + LAN only; datacenter firewall default DROP; TOTP on PVE login. **Exception:** `eagle` via Raspberry Pi Connect (out-of-band by design; Raspberry Pi ID MFA enabled, backup code in Bitwarden) |

### Datacenter firewall (`/etc/pve/firewall/cluster.fw`, live)

All `IN ACCEPT`, then `IN DROP -log warning`:

| Source | Destination | Port | Purpose |
|---|---|---|---|
| <LAN-NET>/24 | .25 / .30 / .20 | ICMP | LAN ping to nodes |
| <LAN-NET>/24 | .30 / .25 / .20 | 8006 | LAN → web UI (all three nodes) |
| <LAN-NET>/24 | .30 / .25 / .20 | 22 | LAN → SSH |
| 100.64.0.0/10 | .30 / .25 / .20 | 8006 | Tailnet → web UI |
| 100.64.0.0/10 | .30 / .25 / .20 | 22 | Tailnet → SSH |
| <STORAGE-NET>/24 | any | any | Storage fabric (NFS, corosync link1, migration) |

Only **destination** ports are set (populating the source port is a self-lockout). Stateful — no outbound rules. Recovery: `pve-firewall stop` or `enable: 0` in `cluster.fw` from a console. Tailnet sources reach pve2/pve3 via the CT 105 subnet router (only pve runs Tailscale on the host).

### Node hardening (12 Oct 2026, from Wazuh SCA)

- **sshd:** `/etc/ssh/sshd_config.d/50-hardening.conf` on all three nodes — `PermitRootLogin prohibit-password`, MaxAuthTries 4, LoginGraceTime 60, ClientAlive 300×3, MaxStartups 10:30:60, ETM-only MACs. Forwarding and password auth retained (clustering/secure migration; console break-glass).
- **auditd:** `/etc/audit/rules.d/50-pve.rules` (13 rules — identity, time and module changes from human sessions only via `auid!=unset`, network config, sshd config, cron). No `execve` (updater cron would flood), not immutable.
- **Misc:** `og-rwx` on `/etc/crontab` and `/etc/cron.*`; telnet client purged.
- **SCA accepted-by-design:** separate partitions, ufw/nftables (pve-firewall owns filtering), AIDE (Wazuh FIM), PAM ageing/pwquality (key-only root admin), sudo, rsyslog/journal-remote (Wazuh collects journald). Verified false positives: shadow, `nullok`, yescrypt, AppArmor installed, chrony user.

### Guest firewalls (default `policy_in: DROP`, `policy_out: ACCEPT`)

| Guest | Inbound allowed |
|---|---|
| CT 131 nephin | 80/tcp from .12, .18 (tunnel connectors), .41 (Euro-Office callbacks), .50 (Uptime Kuma); ICMP from LAN |
| CT 132 knockmore | 3306/tcp from .48 only; ICMP from LAN |
| CT 141 eurooffice | 80/tcp from .12, .18, .48 (Nextcloud internal URL), .50; ICMP from LAN |
| VM 130 gullion | 1514–1515/tcp, 443/tcp, 22/tcp, ICMP from <LAN-NET>/24 (Wazuh agents, dashboard, admin) |

Several other guests have `firewall=1` on the NIC but no rule file — no filtering is enforced for them. **Any new guest firewall must include <EAGLE-IP> if Uptime Kuma monitors the guest**: dropped (not refused) probes stall Kuma's backend until they time out. Diagnostics to firewalled guests must originate from an allowed source (e.g. `pct exec 133 -- curl …`), not from a node.

### Listener hygiene (open item)

Most CTs still run `sshd` on `*:22` (the Nextcloud CTs and connectors have SSH disabled — manage with `pct enter`). pve listens on `0.0.0.0:8765` (Ultimate Updater web UI — blocked by the datacenter DROP) and `*:3128` (spiceproxy); `iperf3` daemon disabled on pve and pve2 (11 Oct). rpcbind 111 on the nodes and CT 101. `eagle` sshd disabled (12 Oct). Tighten as guests are touched.

### Credentials

Production secrets live in Keeper/Vaultwarden only. Notable locations: Nextcloud DB password in `/root/.nextcloud-db.cnf` on CT 132 (600); tunnel tokens in `/etc/cloudflared/<CLUSTER-NAME>-cloud.token` on CT 133/134 (640 root:cloudflared — rotate on both); restic environment `/root/.restic-env` on pve/pve2; SMTP for PVE notifications in `/etc/pve/priv/notifications.cfg`; CT 120 SMTP in its app database; Uptime Kuma push tokens in `/etc/kuma/push.env` (600 root, one `KUMA_<monitor>=` line each; pve2's `ha_health` rotated 1 Nov 2026) and `/etc/smartmontools/kuma.env`; Euro-Office PostgreSQL `ds` password in CT 141 `default.json`/`local.json` `services.CoAuthoring.sql.dbPass` (rotated 1 Nov 2026; Vaultwarden "Euro-Office PostgreSQL ds"); SMB credentials for the pve3 RAG mount in `/root/.smbcreds-oriel` on pve3.

### Two-factor and admin hygiene

TOTP on the PVE login, seed in Google Authenticator and Keeper. Backlog: dedicated admin user (retire `root@pam` for daily use), root password rotation, Tailscale ACL policy push.

---

## 8. Operational runbook

### Patching

The **Ultimate Updater** (formerly BassT23 Proxmox Updater) runs from pve's root crontab, once a day:

```
0 5 * * *  /usr/local/sbin/update -s >> /var/log/ultimate-updater.log 2>&1
```

It updates all three hosts and every running guest, taking `Update_<timestamp>` snapshots first; `REBOOT_IF_NEEDED=true` (guests may reboot unattended). 05:00 is clear of the 02:00 smartd short tests, 02:45 Nextcloud DB dump, ~03:00 restic and 03:09 long tests (verified 31 Oct 2026; the earlier 03:00 and 10:00 runs are gone). Docker guests (CT 109, 120, 124) need `docker compose pull` separately. After PHP updates on CT 131, `systemctl reload php8.4-fpm`. Kernel packages: keep the running kernel and the newest; purge older ones with an explicit list after an `apt-get -s purge` dry run (Proxmox marks kernels manual, so `autoremove` never removes them).

### Daily checks

```bash
pvecm status; ha-manager status; pvesr status      # cluster, HA, replication
zpool status -x; pvesm status                     # pools, storage
free -h; awk '/^size/{printf "ARC %.1f GiB\n",$3/2^30}' /proc/spl/kstat/zfs/arcstats
journalctl -p err -b --no-pager | tail
systemctl --failed --no-pager                     # on pve3 especially: any failed mnt-* unit
```

### After a power cut or unplanned whole-site reboot

1. Confirm quorum (`pvecm status`) and pool health (`zpool status -x`) on all three nodes.
2. On pve3: `systemctl list-units --all -t mount,automount | grep -E 'mnt-|node3'` — every automount `active`; any `failed` `.mount` → `systemctl restart '<unit>'`, then reboot its consumer CT.
3. Kuma: all monitors green, especially Gitea, Paperless, Plex.
4. `uname -r` on each node (an unplanned reboot also moves nodes onto the newest installed kernel).

### Memory management (added Oct 2026)

| Control | Setting | Where |
|---|---|---|
| ZFS ARC cap | pve 10 GiB · **pve2 6 GiB** · **pve3 8 GiB** | `/etc/modprobe.d/zfs.conf` `options zfs zfs_arc_max=<bytes>`, live via `/sys/module/zfs/parameters/zfs_arc_max`, then `update-initramfs -u -k all` |
| Swappiness | **10** on all three nodes (Proxmox Admin Guide, *SWAP on ZFS*) | `/etc/sysctl.d/90-swappiness.conf` — pve2 11 Oct, pve 31 Oct 2026; pve3 already set |
| Database CTs | `swap 0` | CT 132 — the host had pushed InnoDB pages to swap |
| Reclaim host swap | `swapoff -a && swapon -a` when RAM available exceeds swap used | quiet period only; otherwise let it drain |

Sizing rule: sum of guest RAM limits + ARC cap should not exceed host RAM. Check before adding a guest.

### Snapshots

`pct snapshot` / `qm snapshot` for guests on managed volumes. Guests with **bind mounts** (101, 103, 114, 115, 116, 119, 120, 122) cannot be `pct snapshot`-ed — use `zfs snapshot` on the dataset plus a vzdump.

### Migration and HA operations

```bash
# HA guests — always via ha-manager (affinity rules apply)
ha-manager crm-command relocate ct:132 pve2      # Nextcloud failback: DB first, then 131, then 133
ha-manager set vm:113 --state stopped|started    # clean stop/start of an HA VM (applies pending config)

# Non-HA
pct migrate <CTID> <node> --restart --target-storage vmstorage
qm migrate <VMID> <node> --online --with-local-disks --targetstorage vmstorage
```

`qm reboot` can time out on a busy HAOS guest; if a memory change stays pending, stop/start via `ha-manager set`. Nextcloud failover procedure: `nextcloud-INTERNAL.md` §6.

### Quorum recovery

Single-node loss keeps quorum. Only after a double failure: `pvecm expected 1` on the survivor, temporarily.

### Notifications

All vzdump/pvesr/HA events use `notification-mode notification-system`; default matcher (`notice,warning,error`) → target `Mailbox` (SMTP `<SMTP-PROVIDER>`, TLS 465, from `<FROM-ADDRESS>` to root@pam's address). Test: `pvesh create /cluster/notifications/targets/Mailbox/test`. Matcher comment still reads "mail-to-root" (cosmetic backlog). Weekend "backup OK" mails are the heartbeat — silence is a signal.

### Recipes retained

- **Restore a privileged CT as unprivileged** (CT 102 → 122 pattern): `vzdump --mode stop` → `pct restore <NEWID> … --unprivileged 1 --ignore-unpack-errors 1` → strip raw `lxc.` device lines, fresh MAC + temp IP, `nesting=1` → mask `sys-kernel-config.mount`, disable `systemd-networkd-wait-online` → validate → cut over IP → keep source stopped through a soak week. No privileged CTs remain (11 Oct 2026).
- **Digest-pinned compose update** (CT 120 pattern): back up compose file, record outgoing digest, `docker compose pull <service>` (service key, not container name), `up -d`, watch logs, re-pin with `docker image inspect --format '{{index .RepoDigests 0}}'`.
- **New dataset as SMB share:** `zfs create`, `chown 101000:101000`, `pct set 101 -mpN …`, add share block, `systemctl reload smbd`.
- **Convert a host network mount to automount** (23 Nov 2026 pattern): write `/etc/systemd/system/'<unit>.automount'` with `[Automount] Where=<path>` + `TimeoutIdleSec=0` and `[Install] WantedBy=multi-user.target` (create it with `printf … > '<quoted name>'`, never an unquoted editor path); `systemctl daemon-reload`; `systemd-analyze verify`; `systemctl disable '<unit>.mount'`; `systemctl enable '<unit>.automount'` (not `--now` while the path is mounted). For an fstab-generated mount, add `x-systemd.automount,x-systemd.idle-timeout=0` to the fstab line instead.
- **Stale lock:** `rm /var/lock/lxc/pve-config-<CTID>.lock` / `/var/lock/qemu-server/lock-<VMID>.conf`.
- **Lock left by an interrupted vzdump** (`lock: snapshot-delete` / `backup`): confirm no `@vzdump` ZFS snapshot (`zfs list -t snapshot | grep vzdump`), no `vzsnap` mount and no running vzdump (`ps -eo comm,args | awk '$1=="vzdump"'` — not `pgrep -f vzdump`, which matches the checking shell), then `pct unlock <CTID>`. The next vzdump removes the stale snapshot entry from the config. Avoid by letting backups finish; run long jobs in `tmux`.
- **vzdump exclusions:** `pvesh set /cluster/backup/<job-id> --exclude-path '<path>/?*' [--exclude-path …]` — the list is replaced, so restate every path; `?*` keeps the directory and drops its contents. Test with a one-off `vzdump <id> --dumpdir <tmp> --exclude-path …` (outside the backup storage, so job retention is untouched).
- **Inventory export:** Appendix A (`pve-export.sh`) on each node; pull results from a workstation (no SSH server on `<WORKSTATION>`).

---

## 9. Change log & known issues resolved

### December 2026 — local LLM upgrade, Home Assistant on local Assist, Tuya cloud removed

**3–4 Dec.** Ollama 0.32.4 → **0.40.19**; `qwen3.8:27b` pulled and made the model for the chat server (CT 123) and AnythingLLM (CT 124). Chat server: Onyx-style UI, chat rename, tab icon, read-only Home Assistant tools (GET-only token `hybrid-chat`; HA data never sent to the Claude fallback), "Home Assistant" tag on answers that used them. Home Assistant (VM 113, now **.52**): new Ollama integration → `conversation.ollama_conversation` (`qwen3.8:27b`); "Ollama" Assist pipeline set as **preferred**; old dead .150 Ollama entry removed; "Chat" view added to `dashboard-home`. <WORKSTATION> firewalld: 11434 opened to .52. 10 Tuya plugs migrated to **Tuya Local** (3 Dec); **Tuya cloud integration removed** 4 Dec after full HA backup `0a5f9677`. AnythingLLM House workspace tidied (duplicates removed; newest INTERNAL docs embedded). Live audit: all documented service ports answer; PVE now **9.3.1** on all nodes; Proxmox API (read-only token `root@pam!claude-local`, PVEAuditor): all 30 guests running on the documented nodes with documented cores/memory; HA resources 113/121/131/132/133 `started`; node uptime 13.9 days. VM 150 `winmigrate` (.47) is running but does not answer ping (Windows firewall).

**5 Dec.** AnythingLLM: context window set to 32768 (it had been loading its own 16K copy of the model and evicting the shared one), keep-alive 30 min, telemetry off, password on, House workspace on rerank; embedder **bge-m3 → `qwen3-embedding:0.6b`** with all 70 documents re-embedded. Chat server: read-only tools for Paperless, Mealie, Uptime Kuma, Sonarr/Radarr, Seerr, Plex and Audiobookshelf, saved memories and past-chat search (all local-only; Claude fallback limited to web search, PubMed and weather), per-reply model badge and service tags, Help page. Documentation tidied: dated copies merged back, duplicates and superseded versions moved to `archive/2026-12-05/` (manifest inside), PUBLIC/JOPLIN/Word copies regenerated, every runbook header given a *Verified against live* line.

### November 2026 — power-cut mount outage

**20–23 Nov.** Power cut 20 Nov ~21:41 (no UPS). pve3 was back at 21:45, before pve's NFS server; three pve3 host mounts started by the boot target — `mnt-gitea\x2drepos.mount`, `mnt-paperless.mount` (NFS from pve) and the fstab CIFS mount `/mnt/storage-oriel` — timed out after 90 s and were never retried. Gitea (CT 127) and Paperless (CT 126) were down ~70 h; the LLM RAG source in CT 123/124 was empty. Both applications **failed closed** (root-owned empty mount points; nothing written locally). Only `mnt-media` (Plex) — already an automount — survived. Nothing paged: Kuma had no Gitea or Paperless monitor, and Wazuh saw only a level-5 flood (111,126 × rule 40704 from Gitea's restart loop, ~16k/day). Found on 23 Nov during a Wazuh re-count. Recovery: `systemctl restart` of each mount, then `pct reboot` of CT 127, 126, 123 and 124. Permanent fix: hand-written `.automount` units for Gitea and Paperless (`.mount` units disabled), `x-systemd.automount` on the CIFS fstab line; Kuma HTTP monitors for Gitea and Paperless. The RAG mount is CIFS from `oriel` — documented here for the first time (it had been listed as an unconfirmed NFS export). Wazuh: rule 100130 (rootcheck `/dev/.lxc…` → 0; 100201 matched only the boot-id file). Lessons C13–C15, W16, A26.

### October–November 2026 — Nextcloud rebuilt as HA containers; cluster re-baselined

**31 Oct – 1 Nov.** Housekeeping session. **DNS:** `phobos.local` retired after a 14-day query-log check on both Pi-holes (one manual lookup) — dnsmasq line and 31 Local DNS records removed on CT 106/104, Tailscale search domain removed; CT 126 Paperless had been refusing `<LOCAL-DOMAIN>` since the August migration (`ALLOWED_HOSTS` derived from the old `PAPERLESS_URL`) — fixed; six missing records added (`croaghaun`, `beenkeragh`, `pigeonrock`, `gullion`, `nephin`, `knockmore`) → 37 per Pi-hole. **Nodes:** old kernels purged (6.8.x meta + builds on the Gen10s, `7.0.2-6` on pve3, `7.0.14-25` everywhere) with a dry-run guard; `vm.swappiness=10` on pve; smartd `-I 1` on pve; long self-tests confirmed on all 12 devices; updater found already at a single 05:00 run. **Backups:** the pve2 Sunday vzdump ran 5 h 13 m because CT 112 archived its 509 G rootfs (library + 459 G photo copy) — both paths excluded, archive now ~6 GB; this also explains CT 132's Sunday commit stalls (2–86.7 s). A cancelled test vzdump left CT 112 locked (`snapshot-delete`) — cleared with `pct unlock` after verifying no leftovers. **Wazuh:** re-count (127k/week), rules 100200/100201, CT 122 enrolled (31 Active), CT 109 rsyslog purged (its AppArmor profile stayed loaded while disabled). **Secrets:** pve2 `ha-health` Kuma push token rotated by replacing the monitor (no reset in this Kuma version); CT 141 PostgreSQL `ds` password rotated (generated in-CT, set via stdin, both JSON files, save round-trip verified). **Edge:** Cloudflare WAF scanner-path rule merged and extended. **Found already done:** VM 111 destroyed with its certbot token revoked; Nextcloud `wasm` line and leftover apps removed; CT 112 NodeSource key refreshed by the 22 Oct Immich update (`apt-get update` clean on every CT). **Incident (28–29 Oct, to confirm):** Kuma DNS timeouts, `nephin` 503s and photo-sync rsync failures in one window — consistent with the BQ16 firmware forwarding fault before the rollback. Lessons C11–C12, N12–N13, W14–W15, A19–A25.

**18 Oct.** Wazuh first-week tuning (rootcheck/FIM ignores, local rules 100110 and 100120–100123). Review surfaced: an unrestricted NAS key used by CT 112's `nextcloud-photo-sync` — restricted to read-only rrsync from a now-static CT 112 (.21); CT 109 still running a pre-tunnel nginx with a certbot apex certificate expired since June (nginx, certbot timer and redundant rsyslog disabled); `certpull` keys on CT 129 confirmed already restricted.

**12 Oct.** Wazuh 5108 alerts traced to Plex loudness analysis OOM-looping on a 59 GB REMUX in CT 122 (duplicate removed). Wazuh completed: email alerting via a Postfix relay on VM 130, `proxmox-nodes` FIM group with whodata, auditd on the nodes, SCA pass (sshd hardening, cron perms, telnet removed), Phase 3 agents (30 Active), Kuma monitor for `gullion`. `oriel` patched. `eagle` recovered: 141 updates (interrupted dpkg finished via `systemd-run`), `clipper-power` ordering cycle fixed, then the root cause of the modem dying on every soft reboot — PWRKEY was being pulsed on GPIO 8 instead of BCM 6 (per the PIM717 schematic) and RESET (BCM 24) floated low; new `clipper-power.py`; `unattended-upgrades`; sshd disabled; journal persistent. Lessons W7–W11, A11–A16.

**8 Oct.** VM 111 database tuned (slow log, temp tables, 256 M redo log, 768 M buffer pool); VM root disk recovered from 80 % to 67 % (updater backups, previews, journal). VM 111 confirmed as a TurnKey appliance with no supported in-place trixie path, so the decision was taken to rebuild. `datacenter.cfg` found to contain two conflicting `migration:` lines **and a 67 KB pasted copy of this document as comments** — reduced to `keyboard` + `migration: type=insecure,network=<STORAGE-NET>/24`. CT 131 `nephin` and CT 132 `knockmore` built on pve2 (Debian 13, PHP 8.4, MariaDB 11.8; ZFS `recordsize` 1M/16K set before data; `innodb_doublewrite=0` justified by 16K records). CT 133 `croaghaun` added as a second `<CLUSTER-NAME>-cloud` connector.

**9 Oct.** Cut-over: data pre-seeded with rsync (`--chown=100033:100033`), DB dumped and row-count verified (172 tables, 411,376 filecache rows), final delta, tunnel routes repointed from `https://127.0.0.1` to LAN IPs (the old routes had made every request via the new connector fail — `localhost` is per-connector), Euro-Office `StorageUrl` → `http://<NEPHIN-IP>/`, CT 141 hosts pin removed. LAN clients broke because Pi-hole held both a local A record and a `local=/<DOMAIN>/` dnsmasq line — both removed. External storage showed 0 KB until `php-smbclient` was installed. A 504 outage traced to Euro-Office thumbnail generation deadlocking the PHP-FPM pool (each preview holds a worker while DocumentServer fetches the file through another) — previews disabled, pool raised to 24 with `request_terminate_timeout`. HA (`nextcloud-nodes`, `nextcloud-together`), pvesr to pve3, guest firewalls on 131/132, systemd cron timer, nightly DB dump and restic split added. CT 134 `beenkeragh` added on pve3 as a second connector. VM 111 stopped, `onboot 0`. Inventory exports taken from all nodes (basis of this v3.0).

**11 Oct.** pve2 memory pressure fixed (host swap 4.8 G, InnoDB pages in swap): CT 132 `swap 0`, ARC cap 10 → 6 GiB, `vm.swappiness=10`, VM 113 8 → 4 GiB; host now ~15 GiB available. `/var/log/mysql` created on CT 132 (Debian 13 doesn't create it; slow log was silently unwritten). CT 141 guest firewall added; Uptime Kuma (`eagle`) allowed into 131/141 after its probes were dropped and stalled its backend.

Same day: **Wazuh SIEM** built as VM 130 `gullion` on pve3 (Ubuntu 24.04, Wazuh 4.14.8 all-in-one, guest firewall, packages held) replacing the test CT 130; agents on all three nodes. To make room, VM 150 16 → 8 GiB and pve3 ARC 12 → 8 GiB. Privilege audit: every LXC unprivileged (CT 103 note was stale). pve and pve2 guest start order made explicit. Same day: pve3 vzdumps mirrored to pve2 (`tank/replica/node3-dumps`, Mon 06:00 timer run). Export-derived findings re-checked on the nodes themselves: the Immich replica on pve is complete (607 G — the "1.71 G" figure was a misattribution), pve has no `tank/replica/storage` and no orphan `subvol-101-disk-0`, and pve2's 422 G inside `tank/replica` is the `node1-dumps` directory.

Lessons captured in `nextcloud-INTERNAL.md` §8 and `claude/learnings-and-gotchas.md`.

### August 2026 — CT 120 ebook stack rebuilt

Library permissions fault (`attempt to write a readonly database` / `Errno 13`) caused by a root-run `fetch-news` timer leaving container-uid-0 files under a correctly owned mount root. Timer masked, tree re-chowned to uid 1000, image swapped to Calibre-Web NextGen (re-chowns on start, so self-healing). Auto-send diagnosed as per-user and ingest-only; duplicate-format ingest and rate-limited metadata providers addressed. Lessons: `ls -ln` the contents, never test with `docker exec` without `-u`.

### July 2026 — pve3, Plex to Arc A310, NFS fabric, backups, notifications

pve3 joined on two corosync links (QDevice retired; `--use_ssh` because of TFA; firewall briefly blocked the new node; AER storm mitigated). Plex moved from privileged CT 102 to unprivileged CT 122 on pve3 with A310 VAAPI and NFS media (`all_squash`, automount for boot independence). `node3_backup` NFS storage and pve3 vzdump job added; notifications routed to real SMTP. HA + pvesr for CT 121 and VM 113. *arr stack (CT 114–118), Tailscale router (CT 105), Audiobookshelf (CT 119), Vaultwarden (CT 121) added; pve2 pool renamed `tank2` → `tank`. VM 150 Windows 11 P2V. LLM services migrated from Fedora to CT 123–125 (11 Jul).

### June 2026 — data protection Phase 1, admin plane off the internet, Euro-Office

sanoid/syncoid cross-node replication, dump-mirror, restic → Hetzner BX11 with provider-side snapshots and MFA. Proxmox web UI WAN forward removed; Tailscale on the host; datacenter firewall; TOTP. Euro-Office DS 9.3.1 deployed in CT 141 (`default.json` is the live config; `secure_link` secret mismatch) — originally behind Apache on VM 111, now direct via tunnel (Oct 2026).

### May 2026 and earlier

PVE 8.4 → 9.1.9 upgrade (pve2 first; `pve8to9 --full`; `grub-efi-amd64` pre-installed; sysctl only from `/etc/sysctl.d`). nmap baseline (16 May): REST API seen on 3128 (spiceproxy), rpcbind on CT 101, unexplained SOCKS5 on two consumer devices, unknown host .53 — still open for review. Backup path moved off pve2's root LVM. Fedora CIFS client issues (non-breaking spaces in fstab, escaping in creds, setuid `mount.cifs`). NAS `nobody:nogroup` and `/mnt/storage`-inside-rootfs faults fixed by uid mapping and a dedicated dataset.

---

## 10. Explain like I'm 5

**Proxmox** is a big toy box that makes smaller toy boxes (containers) and full toy sets (virtual machines). There are **three** big toy boxes that keep talking to each other, so if one falls asleep the other two still agree on what's true.

**The family cloud** used to live in one big picnic basket by the front door. Now it's three small lunchboxes — one shows you your files, one remembers where everything is, one answers the door — and every five minutes a helper copies the first two into another room. If the first room's lights go out, they're carried next door and opened again. There are two doormen in two rooms, and nobody comes in from the street: everyone checks in at the Cloudflare reception desk first.

**ZFS** is a clever bookshelf that checks every page, takes photos of the shelf, and squashes books to fit more on. Every toy box has a shelf called `tank` — one giant, one medium, one small but very fast.

**Memory.** The middle toy box was trying to hold more toys than it had hands, so it kept dropping some on the floor (swap). We gave the bookshelf's "keep-handy" pile a smaller limit, shrank the smart-home box to the size it actually needs, and told the database box it must never put anything on the floor.

**Fences.** Some little boxes now have fences that only let named friends in. When we put the fences up we forgot the friend who checks everyone is OK (`eagle`), so he stood waiting at the gate until we added him to the list.

**Backups.** Every weekend each toy box photocopies its little boxes; every night the important books are copied to the other toy box and, locked in a safe, to a storage room in Germany. The photo box used to photocopy every single photo every Sunday, which took all night and made the database box wait; now it photocopies only itself, because the photos already have their own nightly copies.

**The power cut.** When all the lights went out, the fast toy box woke up first and went to fetch its books from the big toy box — which was still yawning. It knocked once, gave up, and sat with empty shelves for three days. Now it knocks again every time someone asks for a book.

---

## 11. References

**Proxmox VE** — [Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html) (ZFS on Linux: *Limit ZFS Memory Usage*, *SWAP on ZFS*; Container storage; Firewall) · [High Availability](https://pve.proxmox.com/wiki/High_Availability) · [Storage Replication](https://pve.proxmox.com/wiki/Storage_Replication) · [Cluster Manager](https://pve.proxmox.com/wiki/Cluster_Manager) · [Backup and Restore](https://pve.proxmox.com/wiki/Backup_and_Restore) · [Notifications](https://pve.proxmox.com/pve-docs/chapter-notifications.html) · [Unprivileged LXC](https://pve.proxmox.com/wiki/Unprivileged_LXC_containers) · [NFS storage](https://pve.proxmox.com/wiki/Storage:_NFS)

**Cloudflare** — [Tunnel availability and replicas](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/deploy-tunnels/tunnel-availability/) · [Published application routes](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/routing-to-tunnel/) · [WAF custom rules](https://developers.cloudflare.com/waf/custom-rules/) · [Rules language operators and functions](https://developers.cloudflare.com/ruleset-engine/rules-language/) · [Rate limiting rules](https://developers.cloudflare.com/waf/rate-limiting-rules/)

**Nextcloud** — [Admin manual](https://docs.nextcloud.com/server/latest/admin_manual/) (NGINX, server tuning, background jobs, reverse proxy, migrating)

**ZFS / NFS / systemd** — [OpenZFS docs](https://openzfs.github.io/openzfs-docs/) (workload tuning: InnoDB) · [sanoid/syncoid](https://github.com/jimsalterjrs/sanoid) · `exports(5)`, `nfs(5)`, `systemd.automount(5)`, `systemd.mount(5)` (fstab `x-systemd.automount`, `x-systemd.idle-timeout`), `systemd-fstab-generator(8)`, `systemd-escape(1)`

**GPU / Plex** — [Intel media-driver](https://github.com/intel/media-driver) · [Intel compute-runtime](https://github.com/intel/compute-runtime) · [Plex hardware transcoding](https://support.plex.tv/articles/115002178853-using-hardware-accelerated-streaming/)

**Other** — [restic](https://restic.readthedocs.io/) · [Tailscale](https://tailscale.com/kb/) · [Pi-hole](https://docs.pi-hole.net/) · [Vaultwarden](https://github.com/dani-garcia/vaultwarden/wiki) · [Immich](https://immich.app/docs/overview/introduction) · [Calibre-Web NextGen](https://github.com/new-usemame/Calibre-Web-NextGen) · [Community Scripts](https://community-scripts.github.io/ProxmoxVE/)

---

## 12. Appendices

### Appendix A — Inventory export script (`pve-export.sh`)

Read-only; run as root on each node; writes `/root/pve-export-<node>-<timestamp>.txt` (mode 600) with credential-looking values redacted. Collect by **pulling** from a workstation (`scp 'root@<PVE-IP>:/root/pve-export-*.txt' .`).

Sections captured: node versions, hardware, RAM and ARC; `/etc/network/interfaces`, links with MTU, addresses, routes, Tailscale IP; `zpool list/status`, `zfs list` with recordsize/compression, `pvesm status`, disks; every CT/VM config (description stripped) plus each running CT's OS and listening sockets; `pvecm status`, `corosync.conf`, `datacenter.cfg`, `storage.cfg`, vzdump jobs, replication, HA status/rules, all firewall files; systemd timers, running services, cron, `sanoid.conf`, `/usr/local/{s,}bin`, host listeners. Excludes `/etc/pve/priv/`, `user.cfg`, restic env and script bodies. Source kept with the project tooling (9 Oct 2026 version). **Add** at the next revision: `systemctl list-units --all -t mount,automount` and `/etc/fstab` (credential options redacted) per node.

### Appendix B — Configuration backup script

```bash
#!/bin/bash
# /root/backup_configs.sh — weekly cron
set -euo pipefail
BACKUP_DIR="/root/backup_configs/$(date +%Y%m%d_%H%M%S)"
mkdir -p "$BACKUP_DIR"
cp /etc/pve/storage.cfg /etc/pve/datacenter.cfg /etc/pve/jobs.cfg /etc/pve/replication.cfg "$BACKUP_DIR/"
cp -r /etc/pve/lxc /etc/pve/qemu-server /etc/pve/firewall /etc/pve/ha "$BACKUP_DIR/"
cp /etc/network/interfaces /etc/hosts /etc/modprobe.d/zfs.conf "$BACKUP_DIR/"
zpool status > "$BACKUP_DIR/zpool_status.txt"
zfs list -t all > "$BACKUP_DIR/zfs_list.txt"
pvesm status > "$BACKUP_DIR/pvesm_status.txt"
pvecm status > "$BACKUP_DIR/pvecm_status.txt"
echo "Backup written to $BACKUP_DIR"
```

### Appendix C — CLI quick reference

| Task | Command |
|---|---|
| Cluster / HA / replication | `pvecm status` · `ha-manager status` · `ha-manager rules config` · `pvesr status` |
| Guest config | `pct config <CTID>` · `qm config <VMID>` · `qm pending <VMID>` |
| Enter / run in CT | `pct exec <CTID> -- <cmd>` (reduced PATH — use full paths); multi-line scripts: `pct exec <CTID> -- sh -s <<'EOF' … EOF` (no nested quoting); across nodes: `ssh root@<node> 'pct exec <CTID> -- sh -s' <<'EOF'` |
| Nextcloud occ | `pct exec 131 -- /usr/local/bin/occ <cmd>` |
| Change NIC option safely | `pct set <CTID> -net0 name=eth0,bridge=vmbr0,hwaddr=<MAC>,ip=…,gw=…,firewall=1` |
| Guest firewall | `/etc/pve/firewall/<ID>.fw` — rewrite whole file (cluster FS); live within ~10 s |
| ZFS snapshot | `zfs snapshot tank/<dataset>@<tag>` |
| ARC now | `awk '/^size\|^c_max/{printf "%s %.1f GiB\n",$1,$3/2^30}' /proc/spl/kstat/zfs/arcstats` |
| Numeric ownership | `ls -ln <path>` |
| Docker write test as service user | `docker exec -u 1000:1000 <ctr> sh -c 'touch /p/.t && echo OK'` |
| Tunnel connector registration | `journalctl -u cloudflared-<CLUSTER-NAME>-cloud \| grep 'Registered tunnel connection'` |
| Pi-hole Local DNS | `pihole-FTL --config dns.hosts` · `pihole-FTL --config misc.dnsmasq_lines` · 14-day query check: `pihole-FTL sqlite3 -readonly /etc/pihole/pihole-FTL.db "SELECT domain, client, COUNT(*) FROM queries WHERE domain LIKE '%<name>' …"` (single quotes for SQL strings) |
| vzdump per-guest timings | `pvesh get /nodes/<node>/tasks/<UPID>/log --limit 20000 --output-format json` → grep `Finished Backup of VM` / `archive file size` |
| pve3 network mounts | `systemctl list-units --all -t mount,automount \| grep mnt-` · `findmnt -no SOURCE,FSTYPE <path>` · unit names: `systemd-escape -p --suffix=mount <path>` (always single-quote the result) |

### Appendix D — Glossary

| Term | Meaning |
|---|---|
| CTID / VMID | Guest IDs (shared namespace) |
| pvesr | Proxmox storage replication (ZFS send/receive on a schedule) |
| HA node-affinity / resource-affinity | PVE 9 HA rules: where a resource may run / which resources run together |
| Storage ID vs pool | Proxmox's name for a storage definition vs the ZFS pool it points at |
| ARC | ZFS in-RAM read cache; capped with `zfs_arc_max` |
| Unprivileged CT | LXC with uid shift (container 0 = host 100000) |
| Tunnel connector | `cloudflared` process holding outbound connections to Cloudflare and forwarding to LAN origins |
| vzdump | Proxmox guest backup tool |
| sanoid / syncoid | ZFS snapshot policy tool / snapshot replication tool |
| restic | Encrypted, deduplicated off-site backup |
| QDevice | External quorum vote for two-node clusters (retired here) |
| Automount | systemd unit that mounts a path on first access and retries on every later access, instead of once at boot |

### Appendix E — Backlog

The live backlog is **`TASKS_REMINDERS.md`**. High-priority items at the time of writing: UPS (20 Nov power cut); confirm kernels after the power cut and verify the pve3 automounts at the next reboot; confirm the pve2 Sunday vzdump now ends ~02:00 and CT 132 is stall-free; syncoid `@vzdump` snapshot and restic duplication/stale-path items for CT 112; `ha-health-push` CPU; Tailscale ACL; 8006 restriction; pve3 NVMe mirror; retire CT 103; legacy storage-ID tidy-up; delete soaked rollback copies.

---

*End of document (v3.4, 23 November 2026). Store in your password manager / encrypted vault. Update after every infrastructure change and keep aligned with the sanitised public counterpart and `ARCHITECTURE.md`.*
