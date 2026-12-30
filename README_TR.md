[![License: GPL v3](https://img.shields.io/badge/license-GPLv3-1e1e2e?style=flat-square&labelColor=1e1e2e&color=cba6f7)](LICENSE)
[![OpenTofu](https://img.shields.io/badge/OpenTofu-1.x-1e1e2e?style=flat-square&labelColor=1e1e2e&color=f9e2af&logo=opentofu&logoColor=fff)](https://opentofu.org)
[![libvirt provider](https://img.shields.io/badge/libvirt%20provider-0.8.3-1e1e2e?style=flat-square&labelColor=1e1e2e&color=a6e3a1)](https://github.com/dmacvicar/terraform-provider-libvirt)
[![cloud-init](https://img.shields.io/badge/cloud--init-user--data-1e1e2e?style=flat-square&labelColor=1e1e2e&color=89b4fa)](https://docs.cloud-init.io)
[![KVM](https://img.shields.io/badge/KVM-libvirt-1e1e2e?style=flat-square&labelColor=1e1e2e&color=f38ba8&logo=linux&logoColor=fff)](https://libvirt.org)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-1e1e2e?style=flat-square&labelColor=1e1e2e&color=E95420&logo=ubuntu&logoColor=fff)](https://cloud-images.ubuntu.com/noble/current/)

[🇬🇧 English](README.md) | [🇹🇷 Türkçe](README_TR.md)

# OpenTofu-KVM

OpenTofu, libvirt ve cloud-init ile KVM üzerinde bildirimsel sanal makineler.

VM'lerinizi tek bir map içinde tanımlayın, `tofu apply` çalıştırın ve KVM sunucunuzda SSH'a hazır makineler elde edin: statik IP, kullanıcı, SSH anahtarı, hostname, saat dilimi ve klavye düzeni ilk açılışta ayarlanır.

## Özellikler

- **Tek map, çok VM** – `variables.tf` içindeki `vms` map'ine bir kayıt ekleyin, bir makine daha oluşsun.
- **Yerel ağda statik IP** – VM'ler host köprüsüne (`br0`) bağlanır, ağdaki diğer cihazlar gibi erişilebilir olur.
- **İnce diskler** – her VM diski tek bir cloud imajının copy-on-write katmanıdır.
- **cloud-init ile kurulum** – kullanıcı, parola, SSH anahtarı, hostname, saat dilimi ve klavye konsola dokunmadan ayarlanır.
- **Küçük** – yaklaşık 170 satır yapılandırma; modül yok, sarmalayıcı yok.

## Nasıl çalışır

```mermaid
flowchart LR
    V[variables.tf<br/>vms map] --> T{{tofu apply}}
    I[(Ubuntu cloud imajı)] --> B[temel volume]
    T --> B
    B -->|copy-on-write| D[VM diski]
    T --> C[cloud-init ISO<br/>user-data + network-config]
    D --> VM[libvirt domain]
    C --> VM
    VM --- BR[br0 köprüsü] --- LAN((Yerel ağ))
```

| Dosya | Görevi |
|---|---|
| `main.tf` | Provider, temel imaj, VM başına disk, cloud-init diski ve domain |
| `variables.tf` | `vms` map'i: her sanal makine için bir kayıt |
| `cloud_init.cfg` | cloud-init user-data: hostname, saat dilimi, klavye, kullanıcılar, SSH |
| `network_config.yml` | cloud-init network-config: statik IP, varsayılan rota, DNS |

## Gereksinimler

Donanım sanallaştırması destekleyen ve [OpenTofu](https://opentofu.org/docs/intro/install/) kurulu bir Linux sunucu.

**1. KVM ve libvirt** (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager genisoimage
sudo systemctl enable --now libvirtd
```

**2. Grup üyeliği**

```bash
sudo usermod -aG libvirt,kvm $(whoami)
```

> [!NOTE]
> Grup değişikliğinin etkili olması için oturumu kapatıp tekrar açın.

**3. `br0` adında bir host köprüsü**

VM'ler `br0` köprüsüne bağlanır. Köprü host'ta önceden oluşturulmuş olmalıdır; [libvirt Networking](https://wiki.libvirt.org/Networking.html) rehberindeki "bridged networking" bölümüne bakın.

```bash
ip link show br0
```

> [!WARNING]
> Kablosuz arayüzler Linux host köprüsüne eklenemez.

**4. Cloud imajı**

```bash
sudo wget -P /var/lib/libvirt/images/ https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
```

## Hızlı başlangıç

```bash
git clone https://github.com/murat-akpinar/opentofu-kvm.git
cd opentofu-kvm

# variables.tf dosyasını düzenleyin: adlar, IP'ler, SSH anahtarı, parola hash'i

tofu init
tofu plan
tofu apply
```

`apply` bittiğinde her VM kendini yapılandırır, bir kez yeniden başlar ve ardından erişilebilir olur:

```bash
ssh murat@192.168.1.15
```

Her şeyi kaldırmak için `tofu destroy`.

## Yapılandırma

### Sanal makineler

`variables.tf` içindeki `vms` map'indeki her kayıt bir VM oluşturur:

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

| Alan | Açıklama |
|---|---|
| `name` | VM adı ve hostname. Harf, rakam ve tire kullanın. |
| `ip_address` | Statik IPv4 adresi (`/24` öneki varsayılır). |
| `disk_size_gb` | Disk boyutu (GB). |
| `memory` | Bellek (MB). |
| `vcpu` | Sanal işlemci sayısı. |
| `ssh_key` | SSH public anahtarı; hem kullanıcı hem `root` için yetkilendirilir. |
| `user_name` | Oluşturulacak kullanıcı; parolasız `sudo` yetkisi alır. |
| `password` | SHA-512 parola hash'i; hem kullanıcı hem `root` için kullanılır. |

Parola hash'i üretmek için:

```bash
openssl passwd -6
```

### Ağ

Ağ geçidi, DNS sunucuları ve arayüz adı `network_config.yml` içindedir. Varsayılanlar, ağ geçidi `192.168.1.1` olan bir `192.168.1.0/24` ağını varsayar:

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
> Ağ ayarları yalnızca bu dosyada durur. cloud-init, user-data içine yazılan ağ yapılandırmasını dikkate almaz.

### Diğer ayarlar

| Değiştirmek için | Düzenlenecek yer |
|---|---|
| Saat dilimi (`Europe/Istanbul`) veya klavye düzeni (`tr`) | `cloud_init.cfg` |
| Köprü adı (`br0`) | `main.tf` içindeki `network_interface` |
| Depolama havuzu (`default`) veya temel imaj yolu | `main.tf` |
| Dağıtım | `main.tf` içinde Ubuntu yerine kullanılabilecek, yorum satırı hâlinde bir Debian bloğu var |

## Sorun giderme

| Belirti | Kontrol edin |
|---|---|
| VM'e SSH ile bağlanılamıyor | `variables.tf` içindeki `ssh_key` ve `user_name`; VM ilk açılıştan sonra bir kez yeniden başlar, bir dakika bekleyin. |
| VM'de ağ yok | `network_config.yml` içindeki ağ geçidi, DNS ve arayüz adı; host'ta `br0` var ve açık mı. |
| Parola kabul edilmiyor | `password` düz metin değil, SHA-512 hash olmalı (`openssl passwd -6`). |
| `apply` temel volume'da hata veriyor | Cloud imajı `/var/lib/libvirt/images/` altında yok. |
| cloud-init ne yaptı? | VM içinde: `cloud-init status --long` ve `/var/log/cloud-init-output.log`. |

## Lisans

[GPL-3.0](LICENSE)
