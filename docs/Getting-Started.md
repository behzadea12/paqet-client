# Getting Started

[Documentation](README.md) · [Back to Paqet Client](../README.md)

## 1. Install Paqet

Paqet Client requires Android 7.0+ or 64-bit Windows 10/11. Download the file for your device
from the [latest release](https://github.com/behzadea12/paqet-client/releases/latest).

- **Android:** use [**arm64-v8a**](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-arm64-v8a.apk) on most phones.
  For 32-bit phones use [**armeabi-v7a**](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-armeabi-v7a.apk), and for
  emulators and Chromebooks use [**x86_64**](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-x86_64.apk). If you are
  not sure, use [**universal**](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-universal.apk). Android may ask you to
  allow installs from your browser or file manager.
- **Windows:** use [**setup.exe**](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-windows-x64-setup.exe) (recommended) or [**portable.zip**](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-windows-x64-portable.zip). See [Windows](Windows.md).

To check your download, compare its SHA-256 with the value in
[SHA256SUMS.txt](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS.txt) (Android) or [SHA256SUMS-windows.txt](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS-windows.txt) (Windows). On Linux:

```sh
sha256sum paqet-v0.12.4-arm64-v8a.apk
```

On macOS, use `shasum -a 256` instead.

## 2. Add a server

Open the **Servers** tab and add a configuration in any of these ways:

- **Smart Import from Clipboard** — copy a share link or a subscription
  URL first, and Paqet works out what it is.
- **QR code** — scan a code with the camera.
- **Manually** — enter the details of a server yourself.
- **Links and files** — open a proxy link or an OpenVPN file with Paqet.
  Links opened from outside the app ask for confirmation first.

You can also create a WARP configuration from the **Tools** tab, or add a
Tor profile, if you do not have a server of your own.

## 3. Connect

1. In **Servers**, run **Real Delay Test All** to see which servers respond.
2. Select a server.
3. Go to **Connect** and press the connect button.
4. On Android, allow the VPN request the first time.

To connect another server, select it in the list.

## 4. Useful settings to look at

- **Routing mode** — keep Iranian sites direct with **Bypass Iran**, or
  send everything through the proxy with **Global**.
- **Per-app proxy** — choose which apps use the tunnel.
- **Kill switch** — block traffic if the connection drops.
- **Subscriptions** — set how often they update.
- **Language and theme** — in the appearance settings.
- **App update** — check for app updates manually or automatically.
