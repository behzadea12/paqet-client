# Windows

[Documentation](README.md) · [Back to Paqet Client](../README.md)

Paqet Client is designed for 64-bit Windows 10 and Windows 11.


## Installer or portable

- **Installer** (`.exe`) puts Paqet in Program Files, can install the TUN
  helper service during setup and can register proxy links such as
  `vless://`. This is the recommended choice.
- **Portable** (`.zip`) needs no installation. Extract the whole archive
  and run `paqet_client.exe`, keeping the `core` folder next to it.

Check either download against the SHA-256 checksums published with the same
release. In PowerShell:

```powershell
Get-FileHash .\paqet-v0.12.4-windows-x64-setup.exe -Algorithm SHA256
```

## Windows SmartScreen

When you run Paqet, Windows may show a blue window saying
**"Windows protected your PC"**. This happens because the Windows
installer and app are not digitally code-signed. Microsoft Defender
SmartScreen warns about apps it does not recognize, including unsigned
apps without many downloads. The warning is not a virus or malware
detection and does not by itself mean the file is unsafe.

1. Download Paqet only from the official [Releases](https://github.com/behzadea12/paqet-client/releases/latest) page.
2. Before running it, calculate the SHA-256 hash in PowerShell as shown
   above. For the portable version, replace the file name with
   `paqet-v0.12.4-windows-x64-portable.zip`.
3. Compare the result with the value for that file in [SHA256SUMS-windows.txt](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS-windows.txt).
   If the hashes do not match, do not run the file.
4. If SmartScreen appears, click **More info**, then **Run anyway**.

## TUN mode and system proxy

**Full VPN (TUN)** sends traffic from the whole system through a virtual
network adapter. It uses a small helper service. If the service is not
running, open **Settings** and choose **Install / Start (UAC)** under
**TUN Helper Service**. Windows asks for administrator permission once.

**Proxy Only** runs a local proxy. In this mode you choose how Windows
uses it:

| Option | What it does |
| --- | --- |
| Global System Proxy | Points the Windows system proxy at Paqet |
| PAC Mode (Smart) | Uses a proxy auto-config script so bypass rules apply |
| Proxy Only (Local Port) | Leaves the system proxy alone; set the local port in each app |
| Clear System Proxy | Removes the Windows system proxy |

Your previous system proxy settings are restored when you disconnect.

## Split tunneling

In the per-app settings, pick programs from the running apps or add an
`.exe` yourself to decide which ones use the tunnel.

## Desktop options

- **Start with Windows** opens Paqet when you sign in to Windows.
- **Minimize to System Tray** keeps Paqet in the notification area. Right-click
  the tray icon to connect, disconnect or change mode.
- Paqet reconnects after the computer wakes from sleep or the network
  changes.
