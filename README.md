<div align="center">

<a href="https://github.com/flint-proxy"><img src="https://raw.githubusercontent.com/flint-proxy/.github/main/brand/banner-OpenWrt-nikki.jpg" alt="Nikki, Flint build: Concord or mihomo on OpenWrt routers" width="100%"></a>

<p>
  <a href="https://github.com/flint-proxy/OpenWrt-nikki/releases/latest"><img src="https://img.shields.io/github/v/release/flint-proxy/OpenWrt-nikki?style=flat-square&color=FF6B00&logo=github&label=Flint%20build" alt="Latest release of the Flint build"></a>
  <a href="https://github.com/nikkinikki-org/OpenWrt-nikki"><img src="https://img.shields.io/badge/fork%20of-nikkinikki--org%2FOpenWrt--nikki-162B3D?style=flat-square" alt="Fork of nikkinikki-org/OpenWrt-nikki"></a>
</p>

</div>

![GitHub License](https://img.shields.io/github/license/nikkinikki-org/OpenWrt-nikki?style=for-the-badge&logo=github) ![GitHub Tag](https://img.shields.io/github/v/release/nikkinikki-org/OpenWrt-nikki?style=for-the-badge&logo=github) ![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/nikkinikki-org/OpenWrt-nikki/total?style=for-the-badge&logo=github) ![GitHub Repo stars](https://img.shields.io/github/stars/nikkinikki-org/OpenWrt-nikki?style=for-the-badge&logo=github) [![Telegram](https://img.shields.io/badge/Telegram-gray?style=for-the-badge&logo=telegram)](https://t.me/nikkinikki_org)

English | [中文](README.zh.md)

# Nikki

Transparent Proxy with Mihomo on OpenWrt.

## This fork

[Nikki](https://github.com/nikkinikki-org/OpenWrt-nikki) by its authors, plus the packages of two more [cores](#cores). Questions about these cores belong to [Concord](https://github.com/oviron/concord/issues) and [mihomo](https://github.com/flint-proxy/mihomo/issues) of flint-proxy, not to the authors of Nikki.

`mihomo-flint` is mihomo with the TLS fingerprints of current browsers, for ARM and MIPS too. To install Nikki of this fork, or to put it over the one you have:

```shell
. /etc/openwrt_release
mkdir -p /tmp/nikki && cd /tmp/nikki
wget -O nikki.tar.gz "https://github.com/flint-proxy/OpenWrt-nikki/releases/latest/download/nikki_$DISTRIB_ARCH-openwrt-${DISTRIB_RELEASE%.*}.tar.gz"
tar -xzf nikki.tar.gz

# OpenWrt 24.10, with concord or mihomo-flint as the core
opkg update && opkg install ./concord_*.ipk ./nikki_*.ipk ./luci-app-nikki_*.ipk

# OpenWrt 25.12
# if you installed a core by name, remove it first: apk del mihomo-meta
apk update && apk add --allow-untrusted ./concord-*.apk ./nikki-*.apk ./luci-app-nikki-*.apk
```

`concord` is built for aarch64 and x86_64; elsewhere take `mihomo-flint`. The packages of these two cores are in the archive, not in the feed: where [Cores](#cores) says `concord`, give the file, as above.

## Prerequisites

- OpenWrt >= 24.10
- Linux Kernel >= 5.13
- firewall4

## Feature

- Transparent Proxy (Redirect/TPROXY/TUN, IPv4 and/or IPv6)
- Access Control
- Profile Mixin
- Profile Editor
- Scheduled Restart

## Install & Update

### A. Install From Feed (Recommended)

1. Add Feed

```shell
# only needs to be run once
wget -O - https://github.com/nikkinikki-org/OpenWrt-nikki/raw/refs/heads/main/feed.sh | ash
```

2. Install

```shell
# you can install from shell or `Software` menu in LuCI
# for opkg
opkg install nikki
opkg install luci-app-nikki
opkg install luci-i18n-nikki-zh-cn
# for apk
apk add nikki
apk add luci-app-nikki
apk add luci-i18n-nikki-zh-cn
```

### B. Install From Release

```shell
wget -O - https://github.com/nikkinikki-org/OpenWrt-nikki/raw/refs/heads/main/install.sh | ash
```

## Cores

`nikki` runs whatever provides `/usr/bin/mihomo`. By default that is `mihomo-meta`, `mihomo-alpha` is the other branch of mihomo.

`concord` (aarch64 and x86_64) is [Concord](https://github.com/flint-proxy/concord), a core written in Rust that reads the same profile and takes the same command line as mihomo in about half of its memory. It takes over `/usr/bin/mihomo` while it is installed:

```shell
# for opkg
opkg install concord
opkg remove --force-depends mihomo-meta # optional, frees the flash
/etc/init.d/nikki restart

# go back to mihomo
opkg install mihomo-meta
opkg remove --force-depends concord
/etc/init.d/nikki restart

# for apk, which keeps one core at a time: remove the one you have by name, then add the other
apk del mihomo-meta
apk add concord
/etc/init.d/nikki restart

# go back to mihomo
apk del concord
apk add mihomo-meta
/etc/init.d/nikki restart
```

What does not apply with `concord`: TUN Stack and GSO Max Size (it has one stack), API TLS Listen, Safe Paths and the Go environment variables. A node it cannot run stays in its groups as unavailable, with a warning in the core log, and what is sent through it fails. See its [compatibility notes](https://github.com/flint-proxy/concord/blob/main/docs/compatibility.md).

## Uninstall & Reset

```shell
wget -O - https://github.com/nikkinikki-org/OpenWrt-nikki/raw/refs/heads/main/uninstall.sh | ash
```

## How To Use

See [Wiki](https://github.com/nikkinikki-org/OpenWrt-nikki/wiki)

## How does it work

1. Mixin and Update profile.
2. Run the core.
3. Set scheduled restart.
4. Set ip rule/route
5. Generate nftables and apply it.

Note that the steps above may change base on config.

## Compilation

```shell
# add feed
echo "src-git nikki https://github.com/nikkinikki-org/OpenWrt-nikki.git;main" >> "feeds.conf.default"
# update & install feeds
./scripts/feeds update -a
./scripts/feeds install -a
# make package
make package/luci-app-nikki/compile
```

The package files will be found under `bin/packages/your_architecture/nikki`.

## Dependencies

- ca-bundle
- curl
- yq
- firewall4
- ip-full
- kmod-inet-diag
- kmod-nft-socket
- kmod-nft-tproxy
- kmod-tun
- kmod-dummy

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nikkinikki-org/OpenWrt-nikki)](https://github.com/nikkinikki-org/OpenWrt-nikki/graphs/contributors)

## Special Thanks

- [@ApoisL](https://github.com/apoiston)
- [@xishang0128](https://github.com/xishang0128)
