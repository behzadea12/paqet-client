<div align="center">

[English](README.md) · [فارسی](README.fa.md)

<img src="docs/paqet.png" width="120" alt="لوگوی پکت" />

# کلاینت پکت (Paqet Client)

**کلاینت VPN و پروکسی برای اندروید و ویندوز، با هسته‌های داخلی Xray، sing-box، mihomo و بیشتر.**

[![Latest release](https://img.shields.io/github/v/release/behzadea12/paqet-client?style=for-the-badge&label=Latest%20release&color=0d9488)](https://github.com/behzadea12/paqet-client/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/behzadea12/paqet-client/total?style=for-the-badge&label=Downloads&color=0284c7)](https://github.com/behzadea12/paqet-client/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/behzadea12/paqet-client/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D4?style=for-the-badge)](docs/Windows.md)

[![Stars](https://img.shields.io/github/stars/behzadea12/paqet-client?style=flat-square)](https://github.com/behzadea12/paqet-client/stargazers)
[![Issues](https://img.shields.io/github/issues/behzadea12/paqet-client?style=flat-square)](https://github.com/behzadea12/paqet-client/issues)
[![Release date](https://img.shields.io/github/release-date/behzadea12/paqet-client?style=flat-square)](https://github.com/behzadea12/paqet-client/releases/latest)

[دانلود](https://github.com/behzadea12/paqet-client/releases/latest) · [شروع کار](docs/Getting-Started.md) · [مستندات](docs/README.md) · [سوال‌های رایج](docs/FAQ.md) · [تغییرات](CHANGELOG.md)

</div>

---

## یه نگاه سریع

- **۱۷ هسته‌ی داخلی** — Xray، sing-box، mihomo، AmneziaWG، Tor و بقیه‌ی هسته‌ها
  همراه خود برنامه نصب می‌شن و لازم نیست چیز دیگه‌ای نصب کنی
- **بیشتر از ۳۰ پروتکل** — از VLESS و Hysteria2 گرفته تا WireGuard، OpenVPN،
  OpenConnect و تونل‌های DNS
- **اندروید و ویندوز** — نسخه‌ی اندروید و ویندوز رو می‌تونی دانلود کنی؛ نسخه‌ی
  ویندوز هم حالت TUN داره هم پروکسی سیستم
- **تست تأخیر واقعی** — سرورها رو از مسیر خود هسته تست می‌کنه و می‌تونه
  خودش سریع‌ترین سرور رو انتخاب کنه
- **ابزارهای داخلی** — تست سرعت، آمار مصرف، اسکنر IP کلودفلر، ابزار WARP
  و اسکنر DNS
- **بررسی آپدیت داخل برنامه** — توی تنظیمات، بخش **به‌روزرسانی برنامه**،
  می‌تونی ببینی چه نسخه‌ای داری و آپدیت‌ها رو چک کنی. اگه بخوای، می‌شه
  تنظیمش کنی که خودش این کار رو بکنه
- **۷ زبان** — فارسی، انگلیسی، چینی، روسی، عربی، ترکی و اسپانیایی؛ فارسی
  و عربی هم راست‌به‌چپ نشون داده می‌شن

## تصاویر برنامه

### اندروید

<table dir="rtl" width="100%">
  <tr>
    <td align="center" valign="top" width="25%"><a href="docs/screenshots/fa/mobile-connect.png"><img width="100%" src="docs/screenshots/fa/mobile-connect.png" alt="وصل شدن به سرور"></a><br><b>اتصال</b></td>
    <td align="center" valign="top" width="25%"><a href="docs/screenshots/fa/mobile-servers.png"><img width="100%" src="docs/screenshots/fa/mobile-servers.png" alt="لیست سرورها و تست تأخیر"></a><br><b>سرورها</b></td>
    <td align="center" valign="top" width="25%"><a href="docs/screenshots/fa/mobile-tools.png"><img width="100%" src="docs/screenshots/fa/mobile-tools.png" alt="تست سرعت اینترنت"></a><br><b>ابزارها</b></td>
    <td align="center" valign="top" width="25%"><a href="docs/screenshots/fa/mobile-settings.png"><img width="100%" src="docs/screenshots/fa/mobile-settings.png" alt="تنظیمات برنامه"></a><br><b>تنظیمات</b></td>
  </tr>
</table>

### ویندوز

<p align="center"><a href="docs/screenshots/fa/windows-connect.png"><img src="docs/screenshots/fa/windows-connect.png" width="100%" alt="وصل شدن به سرور توی ویندوز"></a><br><b>اتصال</b></p>

<p align="center"><a href="docs/screenshots/fa/windows-servers.png"><img src="docs/screenshots/fa/windows-servers.png" width="100%" alt="لیست سرورها توی ویندوز"></a><br><b>سرورها</b></p>

سرورهایی که توی عکس‌ها می‌بینی فقط نمونه‌ان. روی هر عکس بزنی، نسخه‌ی بزرگش باز می‌شه.

## معرفی

پکت پروتکل‌های اصلی پروکسی و VPN رو توی یه برنامه جمع کرده. کافیه اشتراک
یا لینکت رو وارد کنی، یه سرور انتخاب کنی و وصل شی. پکت برای هر پروتکل
خودش هسته‌ی مناسب رو انتخاب می‌کنه، ولی اگه بخوای می‌تونی هسته رو عوض کنی.

پکت فقط یه کلاینته و سرور نمی‌فروشه. می‌تونی از کانفیگ خودت یا اشتراکی که
از سرویس‌دهنده‌ت گرفتی استفاده کنی. اگه سرور شخصی نداری هم WARP و Tor
هستن که بدون سرور شخصی کار می‌کنن.

## امکانات

### اتصال

- **همه‌ی هسته‌ها همراه برنامه** — توی بخش مدیریت هسته‌ها می‌بینی چی نصب
  شده و می‌تونی نسخه‌ی دیگه‌ی یه هسته رو امتحان کنی. هسته‌ی داخل برنامه
  همیشه برای مواقع ضروری می‌مونه
- **حالت VPN یا پروکسی** — می‌تونی کل ترافیک دستگاه رو از تونل رد کنی یا
  فقط یه پروکسی محلی راه بندازی برای برنامه‌هایی که خودت تنظیم می‌کنی
- **زنجیره‌ی پروکسی** — می‌تونی از طریق یه سرور به سرور دیگه‌ای وصل شی،
  حتی اگه هسته‌ی اون دو تا فرق داشته باشه
- **تغییر خودکار سرور و توزیع بار** — اگه یه سرور قطع بشه، پکت می‌ره سراغ
  سرور دیگه. می‌تونی اتصال‌ها رو هم بین چند تا سرور پخش کنی
- **Kill Switch** — اگه اتصال قطع بشه، نمی‌ذاره ترافیکت بدون محافظت رد بشه
- **WARP و MASQUE** — همون داخل برنامه می‌تونی کانفیگ Cloudflare WARP
  بسازی و اندپوینت مناسب پیدا کنی
- **Tor و Snowflake** — با Tor وصل شو و اگه لازم بود، پل (Bridge) هم اضافه کن

### سرورها و اضافه کردن کانفیگ

- **اضافه کردن راحت سرور** — از کلیپ‌بورد، کد QR، لینک مستقیم یا فایل،
  یا با وارد کردن دستی اطلاعات سرور
- **پشتیبانی از فرمت‌های مختلف** — لینک‌های اشتراک‌گذاری، فایل YAML کلش و
  mihomo، فایل JSON مخصوص sing-box و Xray، فایل‌های WireGuard و OpenVPN،
  Surge، Surfboard و لینک‌های Happ
- **اشتراک‌ها** — جدا از سرورهای تکی نگه‌داری می‌شن و می‌تونی دستی آپدیتشون
  کنی یا براشون زمان‌بندی بذاری. اگه سرویس‌دهنده‌ت اطلاعات حجم و تاریخ
  انقضا رو بفرسته، اونا رو هم می‌بینی
- **تست تأخیر** — پینگ TCP و تأخیر واقعی رو برای یه سرور یا کل لیست بگیر؛
  لیست رو هم می‌تونی مرتب کنی، توش بگردی یا فیلترش کنی
- **ویرایش هر سرور** — ترنسپورت، TLS، REALITY و هسته‌ی هر سرور رو جدا
  تنظیم کن

### مسیریابی و DNS

- **حالت‌های مسیریابی** — همه‌ی ترافیک از پروکسی، عبور مستقیم شبکه‌ی محلی،
  اتصال مستقیم برای ایران، یا قوانین دلخواه خودت
- **قوانین دلخواه** — مشخص کن کدوم دامنه‌ها و آدرس‌ها مستقیم وصل بشن،
  از پروکسی رد بشن یا بسته بشن، و قوانینت رو به‌صورت پروفایل ذخیره کن
- **بستن تبلیغات** — یه گزینه‌ی اختیاری توی تنظیمات مسیریابی
- **تنظیم DNS** — DNS جدا برای ترافیک خارجی و داخلی، FakeDNS و سرورهای
  DNS دلخواه
- **پروکسی برای هر برنامه** — انتخاب کن همه‌ی برنامه‌ها از پروکسی استفاده
  کنن، فقط برنامه‌هایی که انتخاب کردی، یا همه به‌جز اونایی که انتخاب کردی
- **اشتراک‌گذاری توی شبکه‌ی محلی** — می‌تونی پروکسی محلی رو در اختیار
  دستگاه‌های دیگه‌ی همون شبکه بذاری
- **گزینه‌های پیشرفته** — فرگمنت، نویز UDP، مالتی‌پلکس، MTU، IPv6 و Sniffing

### ابزارها

- **اتصال‌های فعال** — ببین چی داره از تونل رد می‌شه
- **آمار مصرف** — مصرف روزانه‌ت و مصرف هر برنامه رو ببین
- **تست سرعت** — سرعت اتصالت رو بسنج
- **اسکنر IP کلودفلر** — یه IP تمیز کلودفلر پیدا کن که روی اینترنت خودت خوب کار کنه
- **ابزار WARP** — WARP رو راه بنداز و دنبال اندپوینت بگرد
- **اسکنر DNS** — DNSهایی رو پیدا کن که جواب می‌دن و برای تونل DNS مناسبن
- **ابزارهای شبکه** — هاست‌ها رو چک کن و اطلاعات یه IP رو ببین
- **بررسی کانفیگ و ساخت پیلود** — محتویات یه کانفیگ رو ببین یا پیلود HTTP بساز

### اندروید

- با ویجت صفحه‌ی اصلی یا دکمه‌ی تنظیمات سریع وصل و قطع شو
- بعد از روشن شدن گوشی، برنامه خودش وصل می‌شه
- می‌تونی با Tasker یا برنامه‌های اتوماسیون دیگه کنترلش کنی
- IKEv2 توی اندروید ۱۱ و بالاتر از VPN خود سیستم استفاده می‌کنه

### ویندوز

- **حالت TUN** — ترافیک کل سیستم از یه کارت شبکه‌ی مجازی رد می‌شه
- **پروکسی سیستم** — سراسری، PAC، فقط پورت محلی، یا پاک کردن پروکسی
- **تفکیک تونل** — خودت انتخاب کن کدوم برنامه‌ها از تونل استفاده کنن
- **سینی سیستم** — از آیکون کنار ساعت ویندوز وصل شو، حالت رو عوض کن یا
  پنجره‌ی برنامه رو باز کن
- برنامه می‌تونه همراه ویندوز خودکار باز بشه و بعد از بیدار شدن سیستم یا
  عوض شدن شبکه، دوباره وصل بشه
- هم نسخه‌ی نصبی داره هم نسخه‌ی پرتابل

### استفاده‌ی روزمره

- تم روشن و تیره، چند تا ترکیب رنگی و حالت مشکی AMOLED
- حالت حریم خصوصی که آدرس و پورت سرورها رو توی لیست قایم می‌کنه
- از سرورها، اشتراک‌ها و تنظیماتت بکاپ بگیر و هر وقت خواستی برگردونشون
- اگه بخوای، اطلاعاتت به‌صورت رمزنگاری‌شده روی WebDAV یا GitHub Gist خودت
  همگام می‌شه
- می‌تونی توی تنظیمات، آپدیت برنامه رو خودت چک کنی یا بذاری برنامه خودکار
  چکش کنه
- اگه به مشکلی خوردی، می‌تونی لاگ‌ها رو ببینی

## پروتکل‌ها

| دسته | پشتیبانی‌شده |
| --- | --- |
| پروکسی | VLESS · VMess · Trojan · Shadowsocks · ShadowsocksR · Hysteria · Hysteria2 · TUIC · AnyTLS · ShadowTLS · Mieru · Juicity · Snell · NaiveProxy · Brook · SSH · SOCKS · HTTP |
| VPN | WireGuard · AmneziaWG · WARP · MASQUE · OpenVPN · IKEv2 · OpenConnect (AnyConnect) · SSTP · Tailscale |
| تونل DNS | DNSTT (SlowDNS) · NoizDNS · Slipstream |
| ناشناسی | Tor · Snowflake |
| کانفیگ | Clash YAML · JSON خام |
| ترنسپورت | TCP · WebSocket · gRPC · HTTPUpgrade · XHTTP · HTTP/2 · mKCP · QUIC |
| امنیت | TLS · REALITY · ECH |

**هسته‌ها:** Xray-core · sing-box · mihomo · Brook · AmneziaWG · Mieru · Juicity ·
Usque (MASQUE) · NaiveProxy · Tor · Snowflake · DNSTT · NoizDNS · Slipstream ·
OpenVPN · OpenConnect · SSTP

## دانلود

کلاینت پکت v0.12.4 رو می‌تونی از صفحه‌ی [آخرین انتشار](https://github.com/behzadea12/paqet-client/releases/latest) دانلود کنی.

| پلتفرم | فایل | مناسب برای |
| --- | --- | --- |
| اندروید | [arm64-v8a](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-arm64-v8a.apk) | بیشتر گوشی‌ها. بهتره از همین شروع کنی |
| اندروید | [armeabi-v7a](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-armeabi-v7a.apk) | گوشی‌های قدیمی ۳۲ بیتی |
| اندروید | [x86_64](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-x86_64.apk) | شبیه‌سازها و کروم‌بوک‌ها |
| اندروید | [universal](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-universal.apk) | همه‌ی دستگاه‌ها؛ فقط حجمش بیشتره |
| ویندوز x64 | [setup.exe](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-windows-x64-setup.exe) | نصبی (پیشنهاد ما برای ویندوز ۱۰ و ۱۱ نسخه‌ی ۶۴ بیتی) |
| ویندوز x64 | [portable.zip](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/paqet-v0.12.4-windows-x64-portable.zip) | پرتابل، بدون نصب |

> برنامه‌ی پکت روی اندروید ۷ به بالا و ویندوز ۱۰ و ۱۱ نسخه‌ی ۶۴ بیتی کار می‌کنه. اگه می‌خوای مطمئن بشی فایلی که دانلود کردی سالمه، SHA-256 اون رو با [چک‌سام SHA-256 اندروید](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS.txt) یا [چک‌سام SHA-256 ویندوز](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS-windows.txt) مقایسه کن.

> [!NOTE]
> **هشدار SmartScreen در ویندوز:** ممکنه ویندوز بهت پیام «ویندوز از رایانه شما محافظت کرد» (Windows protected your PC) رو نشون بده، چون نسخه‌ی ویندوز برنامه امضای دیجیتال نداره. SmartScreen معمولاً برای برنامه‌هایی که امضا ندارن و هنوز دانلود زیادی نداشتن این پیام رو میاره؛ یعنی ویندوز ویروس یا بدافزاری پیدا نکرده و این پیام هم نشون نمی‌ده که فایل ناامنه.
>
> برای ادامه، روی **اطلاعات بیشتر** (More info) بزن و بعد **اجرا در هر صورت** (Run anyway) رو انتخاب کن. برنامه رو فقط از صفحه‌ی رسمی [انتشارها (Releases)](https://github.com/behzadea12/paqet-client/releases/latest) دانلود کن و SHA-256 فایل رو با [SHA256SUMS-windows.txt](https://github.com/behzadea12/paqet-client/releases/download/v0.12.4/SHA256SUMS-windows.txt) مقایسه کن. با این دستور توی PowerShell می‌تونی SHA-256 رو حساب کنی:
>
> `Get-FileHash .\paqet-v0.12.4-windows-x64-setup.exe -Algorithm SHA256`

## شروع کار

1. **نصب** — پکت رو از صفحه‌ی [آخرین انتشار](https://github.com/behzadea12/paqet-client/releases/latest) دانلود و نصب کن.
2. **اضافه کردن سرور** — لینک یا آدرس اشتراک رو کپی کن و از کلیپ‌بورد وارد
   برنامه کن. می‌تونی کد QR رو هم اسکن کنی یا سرور رو دستی بسازی.
3. **اتصال** — تست تأخیر واقعی رو اجرا کن، یه سرور انتخاب کن و دکمه‌ی
   اتصال رو بزن.

اگه توضیح بیشتری می‌خوای، [راهنمای شروع کار](docs/Getting-Started.md) و
[راهنمای ویندوز](docs/Windows.md) رو بخون (هر دو انگلیسی‌ان).

## پشتیبانی

به مشکلی خوردی یا پیشنهادی داری؟ توی
[issueها](https://github.com/behzadea12/paqet-client/issues/new/choose) بنویس. فقط حواست باشه هیچ‌وقت لینک سرور، آدرس
اشتراک یا رمز عبور واقعی رو نفرستی.

## مجوز

Copyright (c) 2026 Paqet. همه‌ی حقوق محفوظه.

پکت یه نرم‌افزار انحصاریه و کد منبعش منتشر نمی‌شه، ولی استفاده از نسخه‌های
رسمیش رایگانه. شرایط استفاده توی [LICENSE](LICENSE) اومده و لیست اجزایی که
از پروژه‌های دیگه استفاده شده رو می‌تونی توی [licenses](licenses/README.md) ببینی.
