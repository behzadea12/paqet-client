<div align="center">

[English](README.md) · [فارسی](README.fa.md)

<img src="docs/paqet.png" width="120" alt="Paqet logo" />

# Paqet Client

**A VPN and proxy client for Android and Windows, with Xray, sing-box, mihomo and more built in.**

[![Latest release](https://img.shields.io/github/v/release/behzadea12/paqet-client?style=for-the-badge&label=Latest%20release&color=0d9488)](https://github.com/behzadea12/paqet-client/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/behzadea12/paqet-client/total?style=for-the-badge&label=Downloads&color=0284c7)](https://github.com/behzadea12/paqet-client/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/behzadea12/paqet-client/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D4?style=for-the-badge)](docs/Windows.md)

[![Stars](https://img.shields.io/github/stars/behzadea12/paqet-client?style=flat-square)](https://github.com/behzadea12/paqet-client/stargazers)
[![Issues](https://img.shields.io/github/issues/behzadea12/paqet-client?style=flat-square)](https://github.com/behzadea12/paqet-client/issues)
[![Release date](https://img.shields.io/github/release-date/behzadea12/paqet-client?style=flat-square)](https://github.com/behzadea12/paqet-client/releases/latest)

[Download](https://github.com/behzadea12/paqet-client/releases/latest) · [Getting started](docs/Getting-Started.md) · [Documentation](docs/README.md) · [FAQ](docs/FAQ.md) · [Changelog](CHANGELOG.md)

</div>

---

## Highlights

- **17 bundled cores** — Xray, sing-box, mihomo, AmneziaWG, Tor and
  others come with the app. Nothing extra to install
- **Over 30 protocols** — from VLESS and Hysteria2 to WireGuard, OpenVPN,
  OpenConnect and DNS tunnels
- **Android and Windows** — Android 7.0+ and 64-bit Windows 10/11
  (with TUN mode and system proxy)
- **Real delay testing** — test servers through the core itself and let
  Paqet pick the fastest one
- **Built-in toolkit** — speed test, traffic stats, Cloudflare IP scanner,
  WARP and DNS tools
- **Built-in update checks** — see your version and check for updates from
  **App update** in Settings, with optional automatic checks
- **7 languages** — Persian, English, Chinese, Russian, Arabic, Turkish
  and Spanish, with right-to-left layout where it belongs

## Screenshots

### Android

<table width="100%">
  <tr>
    <td align="center" valign="top" width="25%"><a href="docs/screenshots/en/mobile-connect.png"><img width="100%" src="docs/screenshots/en/mobile-connect.png" alt="Paqet Connect screen on Android"></a><br><b>Connect</b></td>
    <td align="center" valign="top" width="25%"><a href="docs/screenshots/en/mobile-servers.png"><img width="100%" src="docs/screenshots/en/mobile-servers.png" alt="Paqet server list on Android"></a><br><b>Servers</b></td>
    <td align="center" valign="top" width="25%"><a href="docs/screenshots/en/mobile-tools.png"><img width="100%" src="docs/screenshots/en/mobile-tools.png" alt="Paqet speed test tools on Android"></a><br><b>Tools</b></td>
    <td align="center" valign="top" width="25%"><a href="docs/screenshots/en/mobile-settings.png"><img width="100%" src="docs/screenshots/en/mobile-settings.png" alt="Paqet settings on Android"></a><br><b>Settings</b></td>
  </tr>
</table>

### Windows

<p align="center"><a href="docs/screenshots/en/windows-connect.png"><img src="docs/screenshots/en/windows-connect.png" width="100%" alt="Paqet Connect screen on Windows"></a><br><b>Connect</b></p>

<p align="center"><a href="docs/screenshots/en/windows-servers.png"><img src="docs/screenshots/en/windows-servers.png" width="100%" alt="Paqet server list on Windows"></a><br><b>Servers</b></p>

The servers shown are examples. Click any screenshot to open the full-size image.

## Overview

Paqet Client brings the major proxy and VPN protocols into one app.
Import a subscription or a link, choose a server and connect. Paqet picks
a suitable core for each protocol, and you can switch cores yourself
when you want to.

Paqet is a client only. It does not sell or run servers, so you use your
own configuration, a subscription from your provider, or one of the
options that need no server of your own, such as WARP or Tor.

## Features

### Connection

- **All cores included** — the core manager shows what is installed and
  lets you try another core version, with the bundled one as a fallback
- **VPN or proxy mode** — send the whole device through the tunnel, or
  run a local proxy for the apps you configure by hand
- **Proxy chaining** — run one server through another, even when the two
  use different cores
- **Failover and load balancing** — switch to another server when one
  fails, or spread connections across servers
- **Kill switch** — blocks traffic if the connection drops
- **WARP and MASQUE** — create a Cloudflare WARP configuration and look
  for a working endpoint in the app
- **Tor and Snowflake** — connect through Tor, with optional bridge lines

### Servers and import

- **Easy import** — clipboard, QR code, deep links and configuration
  files, or fill in a server manually
- **Many formats** — share links, Clash and mihomo YAML, sing-box and Xray
  JSON, WireGuard and OpenVPN files, Surge, Surfboard and Happ links
- **Subscriptions** — kept apart from single servers, updated by hand or
  on a schedule, with traffic and expiry shown when the provider sends them
- **Delay tests** — TCP ping and real delay for one server or the whole
  list, plus sorting, search and filters
- **Per-server editor** — transport, TLS, REALITY and the core used by
  each server

### Routing and DNS

- **Routing modes** — Global, Bypass LAN, Bypass Iran or Custom Rules
- **Custom rules** — send domains and addresses direct, through the proxy,
  or block them, and save rule sets as routing profiles
- **Ad blocking** — an optional switch in the routing settings
- **DNS control** — separate remote and domestic DNS, FakeDNS and custom
  DNS hosts
- **Per-app proxy** — tunnel every app, only the ones you choose, or all
  except the ones you choose
- **LAN sharing** — share the local proxy with other devices on your
  network
- **Advanced options** — fragmentation, UDP noise, multiplexing, MTU,
  IPv6 and sniffing

### Tools

- **Active connections** — see what is going through the tunnel
- **Traffic stats** — usage per day and per app
- **Speed test** — measure the speed of your current connection
- **Cloudflare IP scanner** — find a cleaner Cloudflare IP for your
  network
- **WARP tool** — set up WARP and scan for endpoints
- **DNS scanner** — find resolvers that respond, and ones suited to DNS
  tunnels
- **Network tools** — host check and IP lookup
- **Config inspector and payload builder** — look inside a configuration
  or put together an HTTP payload

### Android

- Connect or disconnect from the home screen widget or the Quick
  Settings tile
- Connect automatically when the phone starts
- Control Paqet from Tasker or other automation apps
- IKEv2 uses the system VPN on Android 11 and newer

### Windows

- **TUN mode** — routes the whole system through a virtual adapter
- **System proxy** — Global, PAC, proxy only, or clear
- **Split tunneling** — choose which programs use the tunnel
- **System tray** — connect, change mode or reopen the window from the tray
- Start with Windows, and reconnect after sleep or a network change
- Installer and portable versions

### Everyday use

- Light and dark themes, several colour palettes and an AMOLED black mode
- Privacy mode to hide server addresses and ports in the list
- Backup and restore for servers, subscriptions and settings
- Optional encrypted sync to your own WebDAV storage or GitHub Gist
- App update checks in Settings, manually or automatically
- Logs when you need to look into a problem

## Protocols

| Category | Supported |
| --- | --- |
| Proxy | VLESS · VMess · Trojan · Shadowsocks · ShadowsocksR · Hysteria · Hysteria2 · TUIC · AnyTLS · ShadowTLS · Mieru · Juicity · Snell · NaiveProxy · Brook · SSH · SOCKS · HTTP |
| VPN | WireGuard · AmneziaWG · WARP · MASQUE · OpenVPN · IKEv2 · OpenConnect (AnyConnect) · SSTP · Tailscale |
| DNS tunnels | DNSTT (SlowDNS) · NoizDNS · Slipstream |
| Anonymity | Tor · Snowflake |
| Configs | Clash YAML · raw JSON |
| Transports | TCP · WebSocket · gRPC · HTTPUpgrade · XHTTP · HTTP/2 · mKCP · QUIC |
| Security | TLS · REALITY · ECH |

**Cores:** Xray-core · sing-box · mihomo · Brook · AmneziaWG · Mieru · Juicity ·
Usque (MASQUE) · NaiveProxy · Tor · Snowflake · DNSTT · NoizDNS · Slipstream ·
OpenVPN · OpenConnect · SSTP

## Download

Paqet Client v0.12.4 is available on the
[latest release](https://github.com/behzadea12/paqet-client/releases/latest) page.

| Platform | Download | Best for |
| --- | --- | --- |
| Android | [arm64-v8a](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-arm64-v8a.apk) | Most phones. Start here |
| Android | [armeabi-v7a](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-armeabi-v7a.apk) | Older 32-bit phones |
| Android | [x86_64](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-x86_64.apk) | Emulators and Chromebooks |
| Android | [universal](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-universal.apk) | Every device, but a larger file |
| Windows x64 | [setup.exe](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-windows-x64-setup.exe) | Recommended installer (Windows 10/11 x64) |
| Windows x64 | [portable.zip](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-windows-x64-portable.zip) | Portable archive, no installation required |

> Requires Android 7.0+ or 64-bit Windows 10/11. Downloads come with [Android SHA-256 checksums](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS.txt) and [Windows SHA-256 checksums](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS-windows.txt) so you can verify your download.

> [!NOTE]
> **Windows SmartScreen:** Windows may show "Windows protected your PC" because the Windows app is not digitally code-signed. SmartScreen warns about unsigned apps that few people have downloaded; this is not a virus or malware detection and does not mean the file is unsafe.
> Click **More info** → **Run anyway** to continue. Download only from the official [Releases](https://github.com/behzadea12/paqet-client/releases/latest) page and compare the SHA-256 with [SHA256SUMS-windows.txt](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS-windows.txt) using PowerShell:
> `Get-FileHash .\paqet-v0.12.4-windows-x64-setup.exe -Algorithm SHA256`

## Getting started

1. **Install** Paqet from the [latest release](https://github.com/behzadea12/paqet-client/releases/latest).
2. **Add a server.** Copy a link or subscription URL and import it from
   the clipboard, scan a QR code, or add one manually.
3. **Connect.** Run a real delay test, pick a server and press the connect
   button.

The [Getting started guide](docs/Getting-Started.md) covers this in more
detail, and [Windows](docs/Windows.md) explains TUN mode and the system proxy.

## Support

Found a bug or have an idea? Open an
[issue](https://github.com/behzadea12/paqet-client/issues/new/choose). Please never include real server links,
subscription URLs or passwords.

## License

Copyright (c) 2026 Paqet. All rights reserved.

Paqet Client is proprietary software and its source code is not published.
The official builds are free to use. See [LICENSE](LICENSE) for the terms
and [licenses](licenses/README.md) for the third-party components it ships with.
