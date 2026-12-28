<div align="center">

# Ox Tunnel

VPN client for Android: WireGuard, AmneziaWG, and V2Ray/Xray configs in one place.

[**Download**](https://github.com/MasterALiReza/OxTunnel/releases/latest) · [Telegram](https://t.me/OxVpN_Net) · [Privacy Policy](https://masteralireza.github.io/OxTunnel/privacy-policy.html)

<img src="screenshots/01-connect-dark.png" width="190"> <img src="screenshots/10-analytics-dark.png" width="190"> <img src="screenshots/02-servers-dark.png" width="190"> <img src="screenshots/03-subs-dark.png" width="190">

<details>
<summary>More screenshots</summary>
<br>
<img src="screenshots/05-connect-light.png" width="190"> <img src="screenshots/07-servers-fa-light.png" width="190"> <img src="screenshots/11-subs-fa-light.png" width="190"> <img src="screenshots/09-connect-fa-dark.png" width="190"> <img src="screenshots/06-settings-dark.png" width="190"> <img src="screenshots/08-smart-connect-dark.png" width="190"> <img src="screenshots/04-manage-dark.png" width="190">
</details>

</div>

<div dir="rtl">

## فارسی

یک اپ ساده و کامل برای تمام کانفیگ‌هایتان: WireGuard، AmneziaWG، VLESS، VMess، Trojan، Shadowsocks و Hysteria2.

### امکانات اصلی

- **صفحهٔ اتصال:** نقشهٔ مسیر تا کشور سرور، زمان اتصال، پینگ و سرعت زندهٔ دانلود و آپلود. دکمهٔ اتصال پایین همهٔ صفحه‌های اصلی است و با یک لمس به سریع‌ترین سرورها یا آخرین سرورهای استفاده‌شده می‌روید.
- **آمار مصرف:** مصرف امروز، ۷ روز و ۳۰ روز با تفکیک دانلود و آپلود، پرمصرف‌ترین سرورها و سقف مصرف روزانه. این آمار فقط روی گوشی خودتان می‌ماند.
- **اتصال خودکار یکپارچه (Auto-Tunnel):** مدیریت خودکار اتصال برای همه سرورهای WireGuard و Xray/V2Ray روی وای‌فای و اینترنت همراه، هماهنگی کامل با اتصال هوشمند، پشتیبانی از میانبرهای صفحه اصلی و اتصال خودکار پس از روشن شدن گوشی.
- **اتصال هوشمند با سه حالت:** در حالت گیمینگ، اگر اتصال بیش از ۳ ثانیه قطع شود، برنامه به نزدیک‌ترین سرور سالم می‌رود که از قبل بی‌صدا بررسی شده است. حالت عادی برای استفادهٔ روزمره است و باتری کمتری مصرف می‌کند. حالت ترید روی همان سرور می‌ماند تا آی‌پی شما عوض نشود.
- **سرورها:** با لمس هر سرور انتخابش کنید؛ اگر وصل باشید، همان لحظه جابه‌جا می‌شوید. نتیجهٔ «تست پینگ» هر سرور به محض پاسخ نمایش داده می‌شود تا منتظر سرورهای خراب نمانید. جست‌وجو بر اساس نام، فیلتر پروتکل و گروه‌بندی هم دارد.
- **اشتراک‌ها:** لینک سابسکریپشن را یک بار اضافه کنید تا سرورها خودکار به‌روز بمانند. حجم باقی‌مانده، روزهای مانده و وضعیت هر اشتراک با یک نگاه پیداست و به‌روزرسانی از طریق خود VPN هم ممکن است.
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

- **Connect page:** a map of the way to your server, connection time, ping, and live download and upload speed. The connect button sits at the bottom of every main page, and one tap moves you to the fastest or most recent servers.
- **Usage stats:** today, 7 days, and 30 days, split into download and upload, with your most used servers and a daily data cap. The numbers never leave your phone.
- **Multi-Protocol Auto-Tunnel:** Seamless rule-based automation across both WireGuard and Xray/V2Ray on Wi-Fi, cellular, and ethernet networks, coordinated with Smart Connect failover, Always-On VPN, Boot, Home Shortcuts, and complete encrypted backup/restore.
- **Smart Connect with three modes:** Gaming moves to a healthy nearby server, checked quietly in advance, when the connection drops for more than 3 seconds. Normal is for everyday use and saves battery. Trade stays on one server so that your IP never changes.
- **Servers:** tap a server to pick it; while connected, the app switches to it at once. Ping results show up as each server answers. Search by name, filter by protocol, and sort servers into groups.
- **Subscriptions:** add a link once and the servers stay up to date. Data left, days left, and the state of each subscription are visible at a glance, and updates can go through the VPN itself.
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
