<div align="center">

# Ox Tunnel

VPN client for Android: WireGuard, AmneziaWG, and V2Ray/Xray configs in one place.

[**Download**](https://github.com/MasterALiReza/OxTunnel/releases/latest) · [Telegram](https://t.me/OxVpN_Net) · [Privacy Policy](https://masteralireza.github.io/OxTunnel/privacy-policy.html)

<img src="screenshots/01-connect-dark.png" width="190"> <img src="screenshots/10-analytics-dark.png" width="190"> <img src="screenshots/02-servers-dark.png" width="190"> <img src="screenshots/03-subs-dark.png" width="190">

<details>
<summary>More screenshots</summary>
<br>
<img src="screenshots/05-connect-light.png" width="190"> <img src="screenshots/08-smart-connect-dark.png" width="190"> <img src="screenshots/11-auto-tunnel-dark.png" width="190"> <img src="screenshots/09-connect-fa-dark.png" width="190"> <img src="screenshots/06-settings-dark.png" width="190"> <img src="screenshots/04-manage-dark.png" width="190"> <img src="screenshots/07-notifications-dark.png" width="190">
</details>

</div>

<div dir="rtl">

## فارسی

یک اپ ساده و کامل برای تمام کانفیگ‌هایتان: WireGuard، AmneziaWG، VLESS، VMess، Trojan، Shadowsocks و Hysteria2.

### امکانات اصلی

- **صفحه اتصال و آمار مصرف پیشرفته:** نقشه واقعی مسیر اتصال همراه با نمودار زنده مصرف ساعتی امروز، آمار کامل روزانه و ماهانه (۷ و ۳۰ روزه) با تفکیک دانلود/آپلود و بیشترین سرورهای استفاده‌شده (کاملاً روی گوشی و بدون خروج اطلاعات)، لیست هوشمند سریع‌ترین و آخرین سرورها متناسب با ارتفاع صفحه و دکمه اتصال متقارن در پایین صفحه.
- **اتصال خودکار یکپارچه (Auto-Tunnel):** مدیریت خودکار اتصال برای همه سرورهای WireGuard و Xray/V2Ray روی وای‌فای و اینترنت همراه، هماهنگی کامل با اتصال هوشمند، پشتیبانی از میانبرهای صفحه اصلی و اتصال خودکار پس از روشن شدن گوشی.
- **اتصال هوشمند (دو حالت جداگانه گیمینگ و عادی):** در حالت گیمینگ، اگر وسط بازی اتصال بیش از ۳ ثانیه قطع شود یا پینگ ندهد، برنامه زیر ۲ ثانیه به نزدیک‌ترین و پایدارترین سرور (با اولویت وایرگارد و سرورهای ایران) متصل می‌شود که بی‌سروصدا در پس‌زمینه بررسی شده است؛ به همراه امکان فعال یا غیرفعال کردن انتقال خودکار به V2Ray و هشدار واضح تغییر IP برای ترید و صرافی.
- **تست پینگ سریع و مدیریت سرورها:** با زدن «تست پینگ» نتیجه هر سرور به محض پاسخ همان لحظه نمایش داده می‌شود تا منتظر سرورهای خراب نمانید، همراه با کلید خاموش/روشن مستقل برای هر سرور.
- **مدیریت اشتراک‌ها:** لینک سابسکریپشن را یک بار اضافه کنید تا سرورها خودکار به‌روز بمانند؛ با نوار خلاصه وضعیت، حجم باقی‌مانده، روزهای مانده، دکمه «به‌روزرسانی همه» و امکان همگام‌سازی از طریق خود VPN.
- **مسیریابی و حریم خصوصی:** عبور مستقیم سایت‌های داخلی (GeoIP/GeoSite)، مسدودسازی تبلیغات و ردیاب‌ها، انتخاب برنامه‌هایی که از VPN رد شوند (Split Tunneling)، DNS رمزنگاری‌شده و حالت Kill Switch.
- **ابزارهای عبور از فیلترینگ (در بخش پیشرفته):** TLS Fragment، UDP Noise، Mux، زنجیره WARP و اسکنر IP تمیز کلادفلر.
- **کاربردی برای استفاده روزمره:** کاشی تنظیمات سریع (Quick Settings)، ویجت صفحه اصلی، آپدیت از داخل اپ، و پشتیبانی کامل از فارسی و انگلیسی در تم تیره و روشن.

### دانلود و نصب

از صفحهٔ [Releases](https://github.com/MasterALiReza/OxTunnel/releases/latest) نسخهٔ مناسب گوشی خود را بگیرید (حداقل اندروید ۸):

- `arm64`: برای تقریباً همهٔ گوشی‌های جدید.
- `armv7`: برای گوشی‌های قدیمی‌تر ۳۲ بیتی.
- فایل بدون پسوند: اگر مطمئن نیستید کدام را انتخاب کنید.

### افزودن اشتراک با یک کلیک از تلگرام

تلگرام در دکمه‌های ربات و پیام‌ها فقط پیوندهای `http(s)` و `tg` را قابل کلیک می‌کند. برای ساخت دکمه «افزودن به آکس تانل» از صفحهٔ پل HTTPS زیر استفاده کنید (توکن داخل `#` فقط روی دستگاه کاربر خوانده می‌شود و به سرور ارسال نمی‌شود):

```
https://masteralireza.github.io/OxTunnel/add#<url-encoded-https-subscription-url>
```

این صفحه اپ را با پیوند `oxtunnel://add?url=<url-encoded>` باز می‌کند و اگر اپ نصب نباشد، دکمه دانلود آخرین نسخه را نشان می‌دهد. آکس تانل پیش از ذخیره همیشه پنجره تأیید را به کاربر نمایش می‌دهد.

</div>

## English

One clean Android client for WireGuard, AmneziaWG, VLESS, VMess, Trojan, Shadowsocks, and Hysteria2.

### What it does

- **Executive Connect Dashboard & On-Device Analytics:** Natural Earth continent route map with an integrated 24-hour usage sparkline, full Executive Analytics screen (`Today 24h`, `7 days`, `30 days`) with interactive charts, protocol-badged Top Servers, and subscription quota tracking (100% on-device), resolution-responsive Fastest/Recent quick-switch list, and centered connect dock.
- **Multi-Protocol Auto-Tunnel:** Seamless rule-based automation across both WireGuard and Xray/V2Ray on Wi-Fi, cellular, and ethernet networks, coordinated with Smart Connect failover, Always-On VPN, Boot, Home Shortcuts, and complete encrypted backup/restore.
- **Mode-Isolated Smart Connect (Gaming & Normal):** Gaming mode detects outages in `<3s` with WireGuard/regional priority, silent background standby quality probing (`StandbyQualityTracker`), and an optional V2Ray fallback toggle; Normal mode handles everyday cross-protocol failover with zero idle background pings, paired with IP-change warnings for IP-sensitive workflows.
- **Subscriptions & Streaming Ping Test:** Sync subscription quotas, expiry countdowns, and health notices automatically (including VPN-routed updates), run streaming per-server `Ping Test` probing that renders results live, and toggle servers independently.
- **Routing & privacy:** Direct routing for domestic sites (GeoIP/GeoSite), ad and tracker blocking, per-app split tunneling, encrypted DNS, and a lockdown kill switch.
- **Censorship tools (Advanced):** TLS Fragment, UDP Noise, Mux, Cloudflare WARP chaining, and a built-in Clean Cloudflare IP scanner.
- **Everyday basics:** Quick Settings tile, home screen widgets, on-device daily traffic stats (nothing leaves your phone), in-app updates, and full English & Persian support with dark and light themes.

### Download

Grab an APK from [Releases](https://github.com/MasterALiReza/OxTunnel/releases/latest) (Android 8.0 or newer):

- `arm64` — most modern phones.
- `armv7` — older 32-bit devices.
- Universal (no arch suffix) — if you are not sure.

Questions and bug reports: [Telegram](https://t.me/OxVpN_Net) or [Issues](https://github.com/MasterALiReza/OxTunnel/issues).

### One-tap Telegram subscription bridge

Telegram inline buttons only support `http(s)://` and `tg://` links. Providers and bots can link users directly through the privacy-preserving GitHub Pages bridge (the URL in `#` stays client-side and is never sent to GitHub):

```
https://masteralireza.github.io/OxTunnel/add#<url-encoded-https-subscription-url>
```

The bridge checks that the link uses `https://`, triggers `oxtunnel://add?url=<url-encoded>`, and shows a download button for the latest release if Ox Tunnel is not installed. Ox Tunnel always asks for confirmation before saving a subscription.

The source code is private. Open-source components used by Ox Tunnel are listed in [NOTICE.md](NOTICE.md). See our [Privacy Policy](https://masteralireza.github.io/OxTunnel/privacy-policy.html).
