# Linux labs on an Apple Silicon Mac

Tested 2026-12-27: macOS 27.3 (M6), VirtualBox 7.2.24, Vagrant 2.4.9.

**If your Mac has only 16 GB RAM:** run one lab at a time and close other heavy apps. `software-lab` and `network-lab` each use 6 GB when all their VMs are running. In `software-lab`, you can start only the VM you need, for example `vagrant up ubuntu-client`.

## One-time setup

```bash
brew install --cask virtualbox vagrant
VBoxManage hostonlynet add --name vagrantnet-vbox1 --netmask 255.255.255.0 --lower-ip 192.168.56.1 --upper-ip 192.168.56.199 --enable
git clone https://github.com/ljknee/cloudobsession-linux-lab.git
```

## Which lab to use

| Folder | Use for | VMs |
|---|---|---|
| `software-lab` | apt, dpkg, dnf, rpm | ubuntu-client, rocky-client, rocky-server |
| `filesystem-lab` | partitions, filesystems, mounts, fstab | one VM, 5 extra disks |
| `storage-lab` | swap, LVM, RAID, quotas | one VM, 6 extra disks |
| `nfs-lab` | NFS, autofs | nfs-server, nfs-client |
| `network-lab` | routing, NAT, firewall, DNS, DHCP | edge-router, internal-fw, server1, server2, client1, client2 |

## Lab diagrams

VMs, IP addresses, and disks in each lab. To edit a diagram, change `diagram.html` in its lab folder and export it to `diagram.png` again.

### software-lab

![software-lab: two clients and a local repository server](software-lab/diagram.png)

### filesystem-lab

![filesystem-lab: five disks: partition, format, mount](filesystem-lab/diagram.png)

### storage-lab

![storage-lab: six disks for swap, RAID, LVM and quota](storage-lab/diagram.png)

### nfs-lab

![nfs-lab: NFS client and server](nfs-lab/diagram.png)

### network-lab

![network-lab: two LANs, firewall and router](network-lab/diagram.png)

## Daily use

Run these inside a lab folder:

```bash
vagrant up              # start
vagrant ssh             # log in (one-VM labs)
vagrant ssh client1     # log in (labs with several VMs)
vagrant halt            # stop, keep your work
vagrant destroy -f      # delete the VMs AND all work in them; `vagrant up` rebuilds
```

- Do not run `software-lab` and `nfs-lab` together. Both use 192.168.56.10.
- In `network-lab`, restart VMs with `vagrant reload <vm>`, not `reboot` inside the VM.
  Otherwise `internal-fw` and `server2` lose their lab route. To repair it:
  `vagrant provision internal-fw server2 --provision-with lab-route`
- Run `lsblk` before any disk command. The extra disks start at `/dev/sdb`.

## VM details

- The VMs run Ubuntu 22.04 and Rocky Linux 9.
- Interface names differ by VM. Check with `ip -br a`:

| VM | Internet (NAT) | Lab networks |
|---|---|---|
| Ubuntu VMs | `eth0` | `eth1` |
| Rocky VMs | `enp0s8` | `enp0s9` |
| internal-fw | `enp0s8` | `enp0s9` transit, `enp0s10` server LAN, `enp0s11` client LAN |


## If `vagrant up` fails with "vmnet_start_interface returned 1001"

The host-only network has an empty address range. Fix it, then run `vagrant up --provision`:

```bash
VBoxManage list hostonlynets
VBoxManage hostonlynet modify --name vagrantnet-vbox1 --lower-ip 192.168.56.1 --upper-ip 192.168.56.199 --enable
```
