# Bui AA Setup & Troubleshooting Guide (MINI Cooper EntryEVO)

**Last updated:** December 10, 2026 (Bui AA v1.1.26)  
**Canonical page:** https://thepixeljockey.cloud/support.html

## 8-Step First-Time Setup (~2 Minutes)

1. **Forget the MINI on your Android phone:** Settings -> Bluetooth -> gear icon next to MINI -> Forget / Unpair.
2. **Delete your phone on the MINI screen:** Communication (or My MINI) -> Manage Mobile Devices -> select phone -> Delete Device.
3. **Copy your phone's real Bluetooth MAC address:** Turn Bluetooth ON, open About Phone -> Status information -> copy Bluetooth address (`AA:BB:CC:DD:EE:FF`, never `02:00:00:00:00:00`).
4. **Paste Bluetooth MAC into Bui AA:** Auto-detected from clipboard.
5. **Unlock Android Auto Developer Mode (first time only):** Open Android Auto Settings -> scroll to bottom -> tap Version 10 times.
6. **Start Android Auto Head Unit Server:** In Android Auto Settings, tap the top-right 3-dot menu -> Start head unit server -> confirm "Head unit server is running" notification appears.
7. **Allow Unrestricted Background Usage:** Tap Open Battery Settings in Bui AA -> App battery usage (or Battery) -> **click on the words "Allow background usage"** (not just the toggle switch!) -> select **Unrestricted** (Samsung: Battery -> Unrestricted; OnePlus/OPPO: Battery usage -> Allow background activity -> Unrestricted).
8. **Pair via Apple CarPlay on MINI:** Ensure phone Wi-Fi is ON and Mobile Hotspot is OFF. On the MINI open Manage Mobile Devices -> Connect New Device -> Apple CarPlay. Tap Start Pairing Mode in Bui AA, confirm the 6-digit PIN on both screens, accept Apple CarPlay on the MINI, and enable Companion Device auto-wake.

## Troubleshooting Reference

### Pairing starts, then fails or drops after 10–15 seconds
- Confirm Wi-Fi is turned ON on your phone.
- Turn OFF Mobile Hotspot / tethering.
- Remove any manually saved MINI Wi-Fi network from Android Saved Wi-Fi Networks.
- If this occurs right after an Android OS update, reboot the phone and restart Head Unit Server.

### Screen stays on "Waiting for Projection"
- Android stops Android Auto's Head Unit Server whenever your phone reboots.
- Reopen Android Auto Settings -> top-right menu -> Start head unit server. Bui AA reconnects automatically within 2 seconds.

### MINI connects in Bluetooth audio mode instead of CarPlay
- On the MINI, open Manage Mobile Devices -> select your phone -> switch to Apple CarPlay.
- If Apple CarPlay is not listed, delete the pairing on BOTH phone and MINI, update to the latest Bui AA, and re-pair via Step 8.
- Smartwatch/fitness app tip: Android has a limited number of simultaneous Bluetooth service slots system-wide. If you use companion apps like Polar Flow, Garmin, or Fitbit, temporarily force-stop them and toggle Bluetooth OFF -> ON once before pairing so CarPlay stays advertised.

### Battery usage & frame-rate modes
- Open Settings & Diagnostics -> Battery & Video Mode:
  - **Balanced (20 fps, default):** ~33% less video power at native resolution.
  - **Battery Saver (15 fps):** 720p cap on high-res displays + Wi-Fi power-save.
  - **Quality (30 fps):** Full 30 fps native resolution.
- Bui AA automatically pauses video encoding when you switch away to the MINI's native menu or FM radio.

### Black screen for ~10 seconds then "Unable to connect" (VPN / Firewall Block)
- Turn OFF any active VPN, Samsung Secure Wi-Fi, or VPN-based ad-blocker/firewall (AdGuard, NetGuard, RethinkDNS, WireGuard, Tailscale, etc.), and turn OFF **"Block connections without VPN"** in Android VPN settings — or exclude Bui AA in your VPN's Split Tunnel list.
- Bui AA detects this automatically and opens a "Having trouble connecting?" interactive diagnostic checklist with 1-tap fix buttons.

### Car pairs, then disconnects after ~5–7 seconds without opening CarPlay
- If your vehicle bonds and drops Bluetooth 5–7 seconds later without opening CarPlay, it likely uses a **Harman/Becker NBT EVO** head unit (found on some 2018+ F60 Countryman 8.8" Navigation Plus and BMW ID5/ID6 vehicles) rather than Magneti Marelli EntryEVO.
- Bui AA automatically detects Harman NBT EVO hardware in pairing diagnostics.

### Waze or Google Maps opens in Light Mode instead of Dark Mode
- Check **Settings & Diagnostics -> Map & UI Night Mode** (**Auto**, **Always Dark**, or **Always Light** — updates live while driving).

### Support & Encrypted Diagnostic Logs
- Tap **Share Log** (or **Share Encrypted Diagnostic Log** in Settings & Diagnostics) in Bui AA to email your end-to-end encrypted `.builog` file (Wi-Fi passwords excluded, readable only by Bui AA Support) to `thepixeljockey@proton.me`.
