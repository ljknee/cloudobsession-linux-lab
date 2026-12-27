# Apple Silicon Mac ပေါ်မှာ Linux Lab တွေ Setup လုပ်နည်း

Apple Silicon Mac (M-series) ပေါ်မှာ Linux လေ့ကျင့်ဖို့ lab ငါးခုပါ။ VirtualBox နဲ့ Vagrant ကို သုံးထားပါတယ်။

စမ်းသပ်ထားတဲ့ version: macOS 27.3၊ VirtualBox 7.2.24၊ Vagrant 2.4.9

**လိုအပ်ချက်:** [Homebrew](https://brew.sh)၊ RAM 16 GB (အကြံပြုချက်)၊ disk နေရာလွတ် 40 GB လောက်၊ internet (ပထမဆုံးအကြိမ် box download 1.5 GB လောက်)

**Mac မှာ RAM 16 GB ပဲ ရှိရင်:** lab တစ်ခုပဲ တစ်ကြိမ်ဖွင့်ပြီး တခြား app အကြီးတွေကို ပိတ်ထားပါ။ `software-lab` နဲ့ `network-lab` က VM အားလုံးဖွင့်ရင် RAM 6 GB စီ သုံးပါတယ်။ `software-lab` မှာ လိုတဲ့ VM ကိုပဲ ဖွင့်ချင်ရင် `vagrant up ubuntu-client` လို့ run ပါ။

## တစ်ကြိမ်ပဲ လုပ်ရမယ့် Setup

**1. VirtualBox နဲ့ Vagrant ကို install လုပ်ပါ။**

```bash
brew install --cask virtualbox vagrant
```

Mac password တောင်းပါလိမ့်မယ်။ macOS က ခွင့်ပြုချက် တောင်းရင် System Settings → Privacy & Security မှာ Allow လုပ်ပါ။

**2. Host-only network ကို ကြိုဖန်တီးပါ။**

```bash
VBoxManage hostonlynet add --name vagrantnet-vbox1 --netmask 255.255.255.0 --lower-ip 192.168.56.1 --upper-ip 192.168.56.199 --enable
```

ဒီအဆင့်ကို ကျော်ရင် `vmnet_start_interface returned 1001` ဆိုတဲ့ error တက်နိုင်ပါတယ်။

**3. Repository ကို clone လုပ်ပြီး lab တစ်ခုကို စဖွင့်ပါ။**

```bash
git clone https://github.com/ljknee/cloudobsession-linux-lab.git
cd cloudobsession-linux-lab/software-lab
vagrant up
vagrant ssh ubuntu-client
```

VM ထဲက ပြန်ထွက်ဖို့ `exit` ရိုက်ပါ။

## ဘယ် Lab ကို သုံးမလဲ

| Folder | လေ့ကျင့်မယ့်အရာ | VM အမည်များ |
|---|---|---|
| `software-lab` | apt, dpkg, dnf, rpm | `ubuntu-client`, `rocky-client`, `rocky-server` |
| `filesystem-lab` | partition, filesystem, mount, fstab | VM တစ်လုံး |
| `storage-lab` | swap, LVM, RAID, quota | VM တစ်လုံး |
| `nfs-lab` | NFS, autofs | `nfs-server`, `nfs-client` |
| `network-lab` | routing, NAT, firewall, DNS, DHCP | `edge-router`, `internal-fw`, `server1`, `server2`, `client1`, `client2` |

## Lab ပုံများ

Lab တစ်ခုစီရဲ့ VM၊ IP address နဲ့ disk တွေကို ပုံနဲ့ ပြထားပါတယ်။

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

## နေ့စဉ်သုံး Command များ

သက်ဆိုင်ရာ lab folder ထဲကနေ run ပါ။

| Command | လုပ်ဆောင်ချက် |
|---|---|
| `vagrant up` | VM တွေကို ဖွင့်မယ် |
| `vagrant ssh <vm>` | VM ထဲ ဝင်မယ် (VM တစ်လုံးတည်းဆိုရင် အမည် မလိုပါ) |
| `vagrant halt` | VM တွေကို ပိတ်မယ်၊ လုပ်ထားတာတွေ မပျက်ပါ |
| `vagrant destroy -f` | VM တွေကို ဖျက်မယ်၊ **လုပ်ထားသမျှ အကုန်ပျက်ပါမယ်** |

## သတိပြုရန်

- `software-lab` နဲ့ `nfs-lab` ကို တစ်ပြိုင်တည်း မဖွင့်ပါနဲ့။ IP address တူနေပါတယ်။
- `network-lab` မှာ VM ကို restart လုပ်ချင်ရင် VM ထဲမှာ `reboot` မလုပ်ဘဲ Mac ကနေ `vagrant reload <vm>` ကို သုံးပါ။
- Disk command တွေ မ run ခင် `lsblk` နဲ့ အရင်စစ်ပါ။ လေ့ကျင့်ဖို့ disk တွေက `/dev/sdb` ကနေ စပါတယ်။
- Interface အမည်တွေက VM အလိုက် မတူပါဘူး။ `ip -br a` နဲ့ စစ်ပါ။ Lab network အတွက် Ubuntu မှာ `eth1`၊ Rocky မှာ `enp0s9` ဖြစ်ပါတယ်။
- VM တွေက Ubuntu 22.04 နဲ့ Rocky Linux 9 ဖြစ်ပါတယ်။

## Error 1001 တက်ခဲ့ရင်

Network ရဲ့ IP range ကို ပြင်ပြီး ပြန်ဖွင့်ပါ။

```bash
VBoxManage hostonlynet modify --name vagrantnet-vbox1 --lower-ip 192.168.56.1 --upper-ip 192.168.56.199 --enable
vagrant up --provision
```
