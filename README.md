# Yet another ImmortalWRT build for Xiaomi RC01

(Yet another) clean ImmortalWRT build for Xiaomi RC01 (aka. BE10000) with BTF / XDP sockets enabled.

Upstream: [`VIKINGYFY/immortalwrt`](https://github.com/VIKINGYFY/immortalwrt)

**It's running on my own hardware but not fully tested yet, use at your own risk.**

## Defaults
- **WAN Port:** `eth3` next to DC plug
- **LAN IP:** `10.1.1.1`
- **Wireless Password:** `12345678`

## Extra Packages
- `dnsmasq-full`
- `kmod-sfp`
- `kmod-usb-storage`
- `qca-ppe-qos`
- `usteer`
- `luci-app-sqm`
- `luci-app-sfp-info`
- `luci-app-xiaomi-controller`
- `fullconenat-sonic`
- `kmod-sched-bpf`
- `kmod-veth`
- `kmod-xdp-sockets-diag`

## Customizations
### eBPF
Kernel built with `CONFIG_KERNEL_DEBUG_INFO_BTF=y`, which enables BTF modules, BPF events, the BPF stream parser, netkit and XDP sockets.

> **Note:** Enabling BTF changes the kernel vermagic, so `kmod-*` packages from the official ImmortalWrt feed will **not** match this firmware. Only userspace packages can be installed from official feeds or mirrors.

### 10GbE / PPE EEE Patch
PHY-side Energy Efficient Ethernet (EEE) advertisements are disabled on Qualcomm PPE ports (`phy_disable_eee()`) since the PPE MAC does not implement LPI. This should prevent 2.5G downshift and periodic TX stalls on `eth10g` (`AQR113C`) with my M4 Mac mini with `AQC113`.

### Full Cone NAT
Full Cone NAT support with `fullconenat-sonic`, enable it on the `wan` zone in Network - Firewall
### Mirror Switch Script
Switch the ImmortalWrt feed mirror with `immortal-mirror` over SSH (see `immortal-mirror list`).
