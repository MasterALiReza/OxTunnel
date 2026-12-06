# Privacy Policy for Ox Tunnel

**Effective Date:** December 6, 2026  
**Developer Contact:** alirezanazari998@gmail.com  
**Application ID:** `com.oxwg.tunnel`

Ox Tunnel ("we", "our", or "the App") is a client-side VPN and proxy tunnel application for Android and Android TV. Your privacy is fundamental to how the App is designed.

## 1. Information We Do Not Collect
We do **not** collect, log, track, sell, or share:
- Your browsing history, DNS queries, IP addresses, or network traffic routed through the VPN tunnel.
- Analytics, crash telemetry, advertising identifiers, or behavioral profiles.
- Your physical GPS location or list of installed applications.

The App contains **no advertisements** and **no third-party analytics SDKs**.

## 2. Information Stored Locally on Your Device
All configuration and state data stays locally on your device inside the App's private storage, including:
- WireGuard, AmneziaWG, and Xray tunnel configurations you import or create.
- Auto-tunnel rules (such as trusted Wi-Fi SSID/BSSID names), split-tunneling selections, DNS preferences, and app settings.
- Local traffic statistics and optional diagnostic logs (only when you enable Local Logging; you can export or clear them at any time).

## 3. Permissions and Why They Are Used
- **Android `VpnService` (`BIND_VPN_SERVICE`):** Used strictly as the App's core functionality to establish an encrypted device-level VPN tunnel to the remote server(s) you configure.
- **Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `ACCESS_BACKGROUND_LOCATION`) — Optional:** Requested only if you enable Wi-Fi SSID-based Auto-Tunneling. Android requires location permission to read the connected Wi-Fi network name (SSID), including in the background while the App is closed. Location data is checked only on-device to match your Wi-Fi rules and is never stored, logged, or transmitted.
- **Installed App List (`QUERY_ALL_PACKAGES`) — Optional Feature Support:** Used locally on-device solely so you can choose which installed apps use or bypass the VPN in **Split Tunneling**. This list never leaves your device.
- **Camera (`CAMERA`) — Optional:** Used only when you scan a QR code to import a tunnel configuration or subscription link.
- **Foreground Services, Boot & Battery Optimization (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_SYSTEM_EXEMPTED`, `RECEIVE_BOOT_COMPLETED`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, `POST_NOTIFICATIONS`):** Used to keep your active VPN tunnel and Auto-Tunnel rules reliable and visible via a persistent notification.

## 4. User-Configured Servers and Subscriptions
Ox Tunnel is a bring-your-own-server / client application. When you connect to a VPN/proxy endpoint or sync a subscription URL, your device communicates directly with the server or subscription host you configured. Those third-party endpoints are operated independently and are governed by their own operators' privacy policies.

## 5. Data Sharing and Deletion
Because we do not collect or store your personal data on developer servers, there is no remote account data to delete. You can delete all local configurations, usage data, and logs at any time from inside the App or by clearing the App's storage / uninstalling the App.

## 6. Children's Privacy
Ox Tunnel is not directed at children under 13, and we do not knowingly collect personal information from children.

## 7. Changes to This Policy
We may update this Privacy Policy from time to time. Updates will be posted on this page with an updated effective date.

## 8. Contact
If you have any questions about this Privacy Policy or security/privacy practices, contact:  
**Email:** alirezanazari998@gmail.com
