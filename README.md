[![License: GPL v3](https://img.shields.io/badge/license-GPLv3-1e1e2e?style=flat-square&labelColor=1e1e2e&color=cba6f7)](LICENSE)
[![OpenTofu](https://img.shields.io/badge/OpenTofu-1.x-1e1e2e?style=flat-square&labelColor=1e1e2e&color=f9e2af&logo=opentofu&logoColor=fff)](https://opentofu.org)
[![libvirt provider](https://img.shields.io/badge/libvirt%20provider-0.8.3-1e1e2e?style=flat-square&labelColor=1e1e2e&color=a6e3a1)](https://github.com/dmacvicar/terraform-provider-libvirt)
[![cloud-init](https://img.shields.io/badge/cloud--init-user--data-1e1e2e?style=flat-square&labelColor=1e1e2e&color=89b4fa)](https://docs.cloud-init.io)
[![KVM](https://img.shields.io/badge/KVM-libvirt-1e1e2e?style=flat-square&labelColor=1e1e2e&color=f38ba8&logo=linux&logoColor=fff)](https://libvirt.org)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-1e1e2e?style=flat-square&labelColor=1e1e2e&color=E95420&logo=ubuntu&logoColor=fff)](https://cloud-images.ubuntu.com/noble/current/)

[🇬🇧 English](README.md) | [🇹🇷 Türkçe](README_TR.md)

# OpenTofu-KVM

Declarative KVM virtual machines with OpenTofu, libvirt and cloud-init.

Describe your VMs in one map, run `tofu apply`, and get ready-to-SSH machines on your KVM host: static IP, user, SSH key, hostname, timezone and keyboard layout are all set on first boot.

## Features

- **One map, many VMs** – add an entry to `vms` in `variables.tf`, get another machine.
- **Static IPs on your LAN** – VMs attach to a host bridge (`br0`), so they are reachable like any other device on the network.
- **Thin disks** – each VM disk is a copy-on-write overlay of a single cloud image.
- **cloud-init provisioning** – user, password, SSH key, hostname, timezone and keyboard without touching the console.
- **Small** – about 170 lines of configuration, no modules, no wrappers.

## How it works

```mermaid
flowchart LR
    V[variables.tf<br/>vms map] --> T{{tofu apply}}
    I[(Ubuntu cloud image)] --> B[base volume]
    T --> B
    B -->|copy-on-write| D[VM disk]
    T --> C[cloud-init ISO<br/>user-data + network-config]
    D --> VM[libvirt domain]
    C --> VM
    VM --- BR[br0 bridge] --- LAN((LAN))
```

| File | Purpose |
|---|---|
| `main.tf` | Provider, base image, per-VM disk, cloud-init disk and domain |
| `variables.tf` | The `vms` map: one entry per virtual machine |
| `cloud_init.cfg` | cloud-init user-data: hostname, timezone, keyboard, users, SSH |
| `network_config.yml` | cloud-init network-config: static IP, default route, DNS |

## Requirements

A Linux host with hardware virtualization and [OpenTofu](https://opentofu.org/docs/intro/install/) installed.

**1. KVM and libvirt** (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager genisoimage
sudo systemctl enable --now libvirtd
```

**2. Group membership**

```bash
sudo usermod -aG libvirt,kvm $(whoami)
```

> [!NOTE]
> Log out and back in for the group change to take effect.

**3. A host bridge named `br0`**

VMs are attached to `br0`. It must already exist on the host; see the "bridged networking" section of the [libvirt Networking](https://wiki.libvirt.org/Networking.html) guide.

```bash
ip link show br0
```

> [!WARNING]
> Wireless interfaces cannot be attached to a Linux host bridge.

**4. The cloud image**

```bash
sudo wget -P /var/lib/libvirt/images/ https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
```

## Quick start

```bash
git clone https://github.com/murat-akpinar/opentofu-kvm.git
cd opentofu-kvm

# edit variables.tf: names, IPs, SSH key, password hash

tofu init
tofu plan
tofu apply
```

When the apply finishes, each VM configures itself, reboots once, and is then reachable:

```bash
ssh murat@192.168.1.15
```

Remove everything with `tofu destroy`.

## Configuration

### Virtual machines

Each entry in the `vms` map in `variables.tf` creates one VM:

```hcl
"vm1" = {
  name         = "ubuntu-vm-1"
  ip_address   = "192.168.1.15"
  disk_size_gb = 60
  memory       = 4096
  vcpu         = 4
  ssh_key      = "ssh-rsa AAAAB3...YourKeyHere"
  user_name    = "murat"
  password     = "$6$random-salt$hashed-password"
}
```

| Field | Description |
|---|---|
| `name` | VM name and hostname. Use letters, digits and hyphens. |
| `ip_address` | Static IPv4 address (a `/24` prefix is assumed). |
| `disk_size_gb` | Disk size in GB. |
| `memory` | Memory in MB. |
| `vcpu` | Number of virtual CPUs. |
| `ssh_key` | SSH public key, authorized for both the user and `root`. |
| `user_name` | User to create, with passwordless `sudo`. |
| `password` | SHA-512 password hash, used for both the user and `root`. |

Generate a password hash with:

```bash
openssl passwd -6
```

### Network

Gateway, DNS servers and the interface name live in `network_config.yml`. The defaults assume a `192.168.1.0/24` network with the gateway at `192.168.1.1`:

```yaml
version: 2
ethernets:
  ens3:
    dhcp4: no
    addresses:
      - ${ip_address}/24
    routes:
      - to: default
        via: 192.168.1.1
    nameservers:
      addresses:
        - 8.8.8.8
        - 8.8.4.4
```

> [!NOTE]
> Network settings belong only in this file. cloud-init ignores network configuration placed in user-data.

### Everything else

| To change | Edit |
|---|---|
| Timezone (`Europe/Istanbul`) or keyboard layout (`tr`) | `cloud_init.cfg` |
| Bridge name (`br0`) | `network_interface` in `main.tf` |
| Storage pool (`default`) or base image path | `main.tf` |
| Distribution | `main.tf` has a commented Debian block to use instead of Ubuntu |

## Troubleshooting

| Symptom | Check |
|---|---|
| Cannot SSH into the VM | `ssh_key` and `user_name` in `variables.tf`; the VM reboots once after first boot, give it a minute. |
| VM has no network | Gateway, DNS and interface name in `network_config.yml`; `br0` exists and is up on the host. |
| Password is rejected | `password` must be a SHA-512 hash (`openssl passwd -6`), not plain text. |
| `apply` fails on the base volume | The cloud image is missing from `/var/lib/libvirt/images/`. |
| What did cloud-init do? | Inside the VM: `cloud-init status --long` and `/var/log/cloud-init-output.log`. |

## License

[GPL-3.0](LICENSE)
