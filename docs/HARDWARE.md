# Hardware

Hostname `serverbollo`.

## Specs

- **Intel N100 (Alder Lake)**: QuickSync iGPU, `/dev/dri/renderD128` (group `render`)
- **16 GB RAM**
- **512 GB SSD** (SATA, ~500 MB/s), holds the OS; `/dev/sdb`
- **Gigabit Ethernet**

## Storage

- **WD external HDD 3.6 TB** (`/dev/sda1`, ext4) mounted on `/media/hdd`, ~1.3 TB used
- fstab options `defaults,nofail,x-systemd.device-timeout=10s 0 2`: a disconnected HDD still
  boots and never drops into maintenance mode
- The share served over Samba is `/media/hdd/BolloNAS`

## Networking

Private addressing in a single /16, split into per-host /24 segments. This server's containers
join the `homelab` Docker network; the bc250 node (PanaderIA) runs its containers on a separate
`panaderia` network. The subnets, gateways, and addresses live in the Ansible inventory and
group vars — not restated here.

## Future upgrades

- More disk space, RAID, or a ZFS/BTRFS filesystem (only worth it on real server hardware)
- A second node: the AMD BC250 box would be its own group in `ansible/hosts` with its own
  playbook, running a different subset of the stacks

## TODO

- Cable management and a case
- Stack-layout symmetry: bc250's stacks nest under `docker/bc250/<stack>/` — decide whether
  this node's should mirror that under `docker/n100/<stack>/` or stay at `docker/<stack>/`

## Related

- [Docs index](README.md)
- [Software and ports](SOFTWARE.md)
- [Docker stacks and network](DOCKER.md)
