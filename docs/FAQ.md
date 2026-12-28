# Frequently Asked Questions

[Documentation](README.md) · [Back to Paqet Client](../README.md)

## Does Paqet come with servers?

No. Paqet is a client. Use a configuration or subscription from your
provider, or set up WARP or Tor in the app.

## Which Android file should I download?

**arm64-v8a** works on almost every phone from the last several years.
Choose **universal** if you are not sure.

## Why does Windows show a SmartScreen warning?

The Windows app is not digitally code-signed, so SmartScreen may warn
that Windows does not recognize it. This is not a virus or malware
detection. If you downloaded Paqet from the official Releases page and
its SHA-256 matches, click **More info**, then **Run anyway**. See
[Windows SmartScreen](Windows.md#windows-smartscreen) for details.

## It says connected, but sites do not load

1. Run a **Real Delay** test on that server. If it times out, try another one.
2. Switch the routing mode to **Global** to see whether a routing rule is
   the cause.
3. Try another remote DNS in the DNS settings.
4. Look in **Logs** for the error the core reported.

## A server works in another app but not here

Open the server in the editor and choose a different core for it. If the
problem stays, check that the transport and TLS settings match the
original configuration.

## Some apps bypass the VPN

Check the per-app proxy settings and make sure the connection mode is
**Full VPN (TUN)** rather than **Proxy Only**.

## Android disconnects Paqet in the background

Some phones close background apps to save battery. Set Paqet's battery
usage to unrestricted and allow it to start automatically in the phone's
own settings.

## How do I move my setup to another device?

Use **Backup & Restore** in Settings, or the encrypted cloud sync with
your own WebDAV storage or GitHub Gist.

## How do I update?

Open **Settings**, go to **App update** and press **Check now**. You can
also turn on automatic checks there, or get the latest version from
[Releases](https://github.com/behzadea12/paqet-client/releases/latest).

## How do I report a bug?

[Open an issue](https://github.com/behzadea12/paqet-client/issues/new/choose) and include your Paqet version,
your device and what you expected to happen. Remove server links,
subscription URLs and passwords before posting.
