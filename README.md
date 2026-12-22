# TASRIF WIFI ZONE — ESP32 Captive Portal & Main Router Hotspot Firmware (v1.0.1)

<div align="center">

**All-in-One ESP32 Captive Portal, Unified DHCP-Takeover Controller, Smart DNS Hijacker, Voucher & QR Billing System, Anti-VPN Guard, Walled Garden & Telegram Alerts**

<p>
  <a href="#english-guide"><strong>🇬🇧 English Documentation</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#bangla-guide"><strong>🇧🇩 বাংলা ডকুমেন্টেশন (Bangla)</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#screenshots-gallery"><strong>📸 Portal &amp; Admin Screenshots (1–19)</strong></a>
</p>

> **Language Selector / ভাষা নির্বাচন করুন:**  
> নিচের যেকোনো ভাষার সেকশনে ক্লিক করে খুলুন বা বন্ধ করুন (**🇬🇧 English** অথবা **🇧🇩 বাংলা**), অথবা উপরের লিংকে ক্লিক করে সরাসরি সেই ভাষায় যান।

</div>

---

<a id="screenshots-gallery"></a>
## 📸 Portal & Admin Dashboard Preview (Screenshots 1–19)

> **Captive Portal UI (`index.html`), Admin Dashboard (`192.168.4.1/admin` / `192.168.1.50/admin`), Voucher & QR Printing, Allowlist / DNS, Wi-Fi Bridge & Cloud Control (`admin.php`):**

| Portal & Dashboard | Portal & Dashboard | Portal & Dashboard |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/1.png" alt="Preview 1" width="280" /><br/><sub><b>Screen #1</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/2.png" alt="Preview 2" width="280" /><br/><sub><b>Screen #2</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/3.png" alt="Preview 3" width="280" /><br/><sub><b>Screen #3</b></sub> |
| <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/4.png" alt="Preview 4" width="280" /><br/><sub><b>Screen #4</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/5.png" alt="Preview 5" width="280" /><br/><sub><b>Screen #5</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/6.png" alt="Preview 6" width="280" /><br/><sub><b>Screen #6</b></sub> |
| <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/7.png" alt="Preview 7" width="280" /><br/><sub><b>Screen #7</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/8.png" alt="Preview 8" width="280" /><br/><sub><b>Screen #8</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/9.png" alt="Preview 9" width="280" /><br/><sub><b>Screen #9</b></sub> |
| <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/10.png" alt="Preview 10" width="280" /><br/><sub><b>Screen #10</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/11.png" alt="Preview 11" width="280" /><br/><sub><b>Screen #11</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/12.png" alt="Preview 12" width="280" /><br/><sub><b>Screen #12</b></sub> |
| <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/13.png" alt="Preview 13" width="280" /><br/><sub><b>Screen #13</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/14.png" alt="Preview 14" width="280" /><br/><sub><b>Screen #14</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/15.png" alt="Preview 15" width="280" /><br/><sub><b>Screen #15</b></sub> |
| <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/16.png" alt="Preview 16" width="280" /><br/><sub><b>Screen #16</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/17.png" alt="Preview 17" width="280" /><br/><sub><b>Screen #17</b></sub> | <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/18.png" alt="Preview 18" width="280" /><br/><sub><b>Screen #18</b></sub> |
| <img src="https://raw.githubusercontent.com/cybershbd/EspHotspot/refs/heads/main/assets/photos/19.png" alt="Preview 19" width="280" /><br/><sub><b>Screen #19</b></sub> |  |  |

---

<a id="english-guide"></a>
<details open>
<summary><h2>🇬🇧 Click Here to Expand / Collapse — Full English Guide</h2></summary>

### 1. Key Features

- **Dual-Mode Hotspot Architecture:**
  - **Main Router DHCP-Takeover Mode (Recommended):** ESP32 connects as STA (`192.168.1.50`) to your main router (with Main Router DHCP **OFF**), runs a unified UDP `:67` DHCP server, traps unauthorized/expired clients via Strict Gateway + Selective DNS Hijacking (`:53`), and lets authorized/whitelisted devices route at **full router speed** directly through the Main Router Gateway!
  - **Standalone SoftAP + lwIP NAPT Mode:** Guests can also connect directly to ESP32's own Wi-Fi AP (`TASRIF WIFI ZONE` at `192.168.4.1`) with NAPT internet sharing enabled.
- **Zero-Bypass Cut-Off & Instant Portal Popup:**
  - Supports **Android**, **iOS / macOS (RFC 8908 / 8910 `/capport`)**, and **Windows NCSI** captive portal auto-detection.
  - **Captive Probe Protection:** Ensures OS connectivity check domains never get bypassed by Allowlist/Walled Garden rules, so the captive portal always pops up reliably.
  - **Short Voucher Lease + `DHCPNAK` & SoftAP Deauth:** Cuts off expired devices within seconds and automatically re-opens the login portal.
- **Voucher, Package & Online Order System:**
  - Create **single** or **bulk batches** of vouchers, track active/unused/expired status, and print **SVG QR Voucher Cards**.
  - Built-in package cards with speed labels (optional hide/show) and **bKash / Nagad / Rocket** payment order submission & instant admin approval.
  - **Free Trial Mode:** Configurable daily trial minutes per MAC address.
- **Whitelist / IoT, Anti-VPN & Allowlist / DNS:**
  - **Whitelist / IoT:** Permanent LittleFS MAC bypass for CCTV, Smart TV, ESP devices, or VIP phones + **One-Time Admin Auto-Whitelist Reset**.
  - **VPN & Blacklist Guard:** Detects WireGuard, OpenVPN, L2TP, PPTP, Shadowsocks, SOCKS5, Apple Private Relay & DoH/VPN domains with toggleable auto-blacklist.
  - **Dedicated Allowlist / DNS Page:** Manage **Allowed Private DNS Domains/IPs** (e.g. AdGuard `94.140.14.14`, NextDNS) and **Walled Garden Wildcard Domains** (e.g. `*.bka.sh`, `*.firebaseio.com`) with automatic `*.` formatting & one-click delete.
- **Telegram Alerts & Remote Cloud Control:**
  - Instant formatted Telegram alerts for **New Connected Devices** and **New Package Orders** (supports both Local Bot + Firebase Master Bot).
  - **Firebase License & Remote Control (`admin.php`):** Device approval, validity expiry, remote sync & master Telegram switch. *(Before Firebase approval, only Voucher Generation & Factory Reset / permitted controls are restricted safely.)*
- **24/7 Stability Hardening (v1.0.1):**
  - Lock-free packet hooks offloaded safely to `tcpip_thread`, cached NTP epoch (no Newlib time-lock contention), LRU MAC cache eviction, 12 KB TLS worker stack, heap guards, and gentle STA reconnect backoff.

---

### 2. Supported ESP32 Boards & Hardware

| Board / Chip Family | Support Status | Flash / RAM Notes | Auto-Mapped Pins |
| :--- | :---: | :--- | :--- |
| **HW-394 ESP32 DevKit V1 (30-Pin Type-C, `ESP32-WROOM-32D`)** | **Primary / Best** | 4 MB Flash, 520 KB SRAM (No PSRAM), CH340C | LED: `GPIO2` · BOOT: `GPIO0` |
| **Classic ESP32** *(DevKitC, NodeMCU-32S, WROOM-32 / 32E / 32U, WROVER)* | **Full Support** | Requires ≥ 4 MB Flash | LED: `GPIO2` · BOOT: `GPIO0` |
| **ESP32-S3** *(DevKitC-1, N4/N8/N16)* | **Supported** | Select `ESP32S3 Dev Module` / `esp32-s3-devkitc-1` | LED: `GPIO2` · BOOT: `GPIO0` |
| **ESP32-C3** *(DevKitM-1 / SuperMini, ≥ 4 MB)* | **Supported** | RISC-V single-core, Core 2.x/3.x+ | LED: `GPIO8` · BOOT: `GPIO9` |
| **ESP32-C6 / ESP32-S2** *(≥ 4 MB Flash)* | **Supported** | Core 3.x+ recommended for C6 | S2: `GPIO15/0` · C6: `GPIO15/9` |
| **ESP32-H2 / ESP8266** | **Not Supported** | No Wi-Fi on H2; insufficient SDK/RAM on ESP8266 | — |

> **Power Supply Warning:** Always power the ESP32 with a stable **5V 1A–2A USB Type-C** adapter (or **5V–9V** on `VIN`). Avoid **12V** on `VIN`, as `AMS1117-3.3` can overheat during continuous Wi-Fi load.

---

### 3. Pre-Flash Configuration (`config.h` or Studio UI)

You can customize defaults either from the **Configure** tab in the Studio web app before downloading `TasrifWifiHotspot_ESP32.zip`, or by editing `TasrifWifiHotspot/config.h` directly (keep saved as **UTF-8**):

1. **Branding & Portal Defaults:**
   - `HS_PORTAL_TITLE_DEFAULT`: `"TASRIF WIFI ZONE"`
   - `HS_AP_SSID_DEFAULT`: `"TASRIF WIFI ZONE"` (Open ESP32 Hotspot AP)
   - `HS_AP_IP_A..D`: `192.168.4.1`
2. **Upstream Main Router Defaults:**
   - `HS_STA_SSID_DEFAULT`: `"『TASRIF』ᴮᴬᴰʙᴏʏ"` *(2.4 GHz only; max 32 UTF-8 bytes)*
   - `HS_STA_PASS_DEFAULT`: `"SH@TASRIF"`
   - `HS_STA_IP_STR_DEFAULT`: `"192.168.1.50"` *(Must match your router subnet, e.g. `192.168.0.50` if router is `192.168.0.1`)*
   - `HS_STA_GW_STR_DEFAULT`: `"192.168.1.1"`
3. **Payment & Support Numbers:**
   - `HS_SUPPORT_PHONE_DEFAULT`, `HS_BKASH_DEFAULT`, `HS_NAGAD_DEFAULT`, `HS_ROCKET_DEFAULT`
4. **Initial Admin Password & Seed Whitelist:**
   - Set `HS_INITIAL_ADMIN_PASS` (or leave `""` to set it on first login at `/admin`).
   - Add permanent IoT/CCTV MACs in `HS_SEED_WHITELIST[]`.

---

### 4. How to Flash the Firmware

#### Option A: Arduino IDE (Recommended for Beginners)
1. Install **WCH CH341SER** USB driver if your PC does not detect the COM port, and use a **data-capable USB Type-C cable**.
2. Install **ESP32 by Espressif Systems** via Boards Manager (**Core `v2.0.14+`** or **`v3.0.x / v3.1.x+`**).
3. Install **`ArduinoJson`** by **Benoit Blanchon** (**v6.x or v7.x**) via Library Manager.
4. Extract `TasrifWifiHotspot_ESP32.zip` and open `TasrifWifiHotspot/TasrifWifiHotspot.ino`.
5. Configure **Tools** menu:
   | Tool Setting | Required Value |
   | :--- | :--- |
   | **Board** | `ESP32 Dev Module` *(or S3/C3/C6 equivalent)* |
   | **Flash Mode** | `DIO` |
   | **Flash Size** | `4MB (32Mb)` |
   | **Flash Frequency** | `80MHz` |
   | **Partition Scheme** | `Huge APP (3MB No OTA/1MB SPIFFS)` |
   | **PSRAM** | `Disabled` *(unless your board explicitly has PSRAM)* |
   | **CPU Frequency** | `240MHz (WiFi/BT)` |
   | **Upload Speed** | `460800` *(drop to `115200` if flashing fails)* |
6. Click **Upload**. *(If stuck at `Connecting.....`, hold the **BOOT** button for 1–2 seconds.)*
7. Open **Serial Monitor** at **`115200` baud** to verify `[FS] LittleFS mounted`, `[AP]`, `[DHCP]`, and `[HTTP] WebServer listening on port 80`.

#### Option B: PlatformIO (VS Code)
1. Open the extracted `TasrifWifiHotspot/` folder in VS Code with PlatformIO installed.
2. `platformio.ini` is already preconfigured (`esp32doit-devkit-v1`, `huge_app.csv`, `littlefs`, `ArduinoJson`). For C3/S3, uncomment the matching `[env:...]` block in `platformio.ini`.
3. Run:
   ```bash
   pio run -t upload
   pio device monitor -b 115200
   ```

---

### 5. Connect to Main Router & Setup Static IP in ESP32 Admin

1. Power on the ESP32 and connect your phone/PC to ESP32's Wi-Fi: **`TASRIF WIFI ZONE`** (Open / No password).
2. Open browser and go to: **`http://192.168.4.1/admin`**
3. On first visit, create your **Admin Password** (minimum 6 characters).
4. Open the **`Wi-Fi Scan / Bridge`** tab from the sidebar:
   - Click **`Scan Wi-Fi`** and tap your **2.4 GHz Main Router SSID** *(ESP32 does not support 5 GHz-only SSIDs)*.
   - Enter the **Main Router Wi-Fi Password**.
   - Set IP fields matching your router's subnet:
     - **If Main Router is `192.168.1.1`:**  
       - ESP32 Static IP: `192.168.1.50` *(pick an unused IP outside `.100–.200`)*  
       - Main Router Gateway IP: `192.168.1.1`  
       - Upstream DNS: `8.8.8.8`
     - **If Main Router is `192.168.0.1`:**  
       - ESP32 Static IP: `192.168.0.50`  
       - Main Router Gateway IP: `192.168.0.1`  
       - Upstream DNS: `8.8.8.8`
   - Keep **`DHCP Takeover`** and **`Strict Internet Block`** checked (for the best mode below).
   - Click **`Save & Connect Bridge`**.
5. Once connected, onboard **Blue LED `D2` (`GPIO2`)** turns **Solid ON**, and you can open Admin from your Main Router Wi-Fi too at **`http://192.168.1.50/admin`** (or your chosen Static IP).

> **Important Main Router Settings:** Keep **2.4 GHz** enabled, **Channel Width `20MHz`**, Security **`WPA2-PSK (AES)`**, and **AP / Client Isolation = OFF** so Admin Panel & DHCP work seamlessly.

---

### 6. DHCP Comparison: Turn Off DHCP on Router or ESP32? (Which is Best?)

| Setup Option | Main Router DHCP | ESP32 DHCP Takeover | How It Works | Best For |
| :--- | :---: | :---: | :--- | :--- |
| **Option 1: Router DHCP OFF + ESP32 DHCP ON *(BEST & RECOMMENDED)*** | **OFF** | **ON** (+ Strict Block ON) | ESP32 hands out LAN IPs (`.100–.200`). **Unauthorized users** get `GW = 192.168.1.50` + `DNS = 192.168.1.50` (all internet blocked, captive portal pops up). **Authorized users** automatically receive `GW = 192.168.1.1` (full router Wi-Fi speed!) and `DHCPNAK` cut-off when voucher expires. | **ISP / Wi-Fi Zone / Home & Shop Hotspots** wanting full router speed, unlimited LAN clients, & zero-bypass voucher control |
| **Option 2: Router DHCP ON + ESP32 SoftAP NAPT** | **ON** | **OFF** | Main router manages its own LAN normally (no captive portal on main router Wi-Fi). Guests connect strictly to ESP32's SoftAP (`TASRIF WIFI ZONE`, `192.168.4.x`) and ESP32 routes traffic via lwIP NAPT. | **Testing or Private Main Wi-Fi** where main router users should stay untouched and only `TASRIF WIFI ZONE` guests see the portal |

> **Warning:** **NEVER leave BOTH DHCP servers active on the same Main Router LAN subnet!** If Main Router DHCP is **ON**, uncheck **DHCP Takeover** inside ESP32 Admin. For the best hotspot experience with full speed on Main Router Wi-Fi, **Option 1 (Main Router DHCP OFF + ESP32 DHCP Takeover ON)** is strongly recommended.

---

### 7. Hardware Controls (LED & BOOT Button)

- **`D2` Blue LED (`GPIO2`):** Solid ON = Connected to Main Router; 1s Blink = Retrying WAN; Fast Blink = Reset hold active.
- **`BOOT` Button (`GPIO0`):**
  - Hold **5 seconds** (release before 10s): Resets `/config.json` (Wi-Fi/Admin password) while **keeping** vouchers & whitelist.
  - Hold **10 seconds**: Full **LittleFS Factory Reset** & reboot.

</details>

---

<a id="bangla-guide"></a>
<details open>
<summary><h2>🇧🇩 বাংলায় পড়তে এখানে ক্লিক করুন (খুলুন / বন্ধ করুন — সম্পূর্ণ বাংলা গাইড)</h2></summary>

### ১. প্রধান ফিচারসমূহ (Key Features)

- **ডুয়াল-মোড হটস্পট সিস্টেম:**
  - **Main Router DHCP-Takeover মোড (সবচেয়ে সেরা):** ESP32 আপনার মেইন রাউটারের সাথে Static IP (`192.168.1.50`) দিয়ে কানেক্ট হয় (মেইন রাউটারের DHCP **OFF** রেখে)। ESP32 নিজেই LAN-এর DHCP (`:67`) এবং Smart DNS (`:53`) পরিচালনা করে। ভাউচার ছাড়া ইউজারদের গেটওয়ে ESP32-তে লক থাকে, আর ভাউচার/হোয়াইটলিস্ট পেলে সরাসরি মেইন রাউটার দিয়ে **ফুল স্পিডে** ইন্টারনেট চালায়।
  - **SoftAP + lwIP NAPT মোড:** চাইলে অতিথিরা সরাসরি ESP32-এর নিজস্ব Wi-Fi (`TASRIF WIFI ZONE` / `192.168.4.1`) ব্যবহার করেও ইন্টারনেট চালাতে পারবে।
- **জিরো-বাইপাস সিকিউরিটি ও অটো ক্যাপটিভ পোর্টাল:**
  - Android, iPhone/iOS (RFC 8908/8910 `/capport`) এবং Windows ডিভাইসে অটো লগইন পোর্টাল ওপেন হয়।
  - **Captive Probe Protection:** Walled Garden / Allowlist-এ কোনো ডোমেইন অ্যাড থাকলেও ক্যাপটিভ পোর্টাল অটো ডিসমিস হয় না।
  - ভাউচারের মেয়াদ শেষ হওয়ার সাথে সাথে `DHCPNAK` ও SoftAP Deauth পাঠিয়ে সংযোগ কেটে দেয় এবং পুনরায় পোর্টাল ওপেন করে।
- **ভাউচার, প্যাকেজ ও অনলাইন অর্ডার সিস্টেম:**
  - সিঙ্গেল বা বাল্ক ভাউচার তৈরি, মেয়াদ ও স্ট্যাটাস ট্র্যাকিং এবং **QR কোড সহ প্রিন্টযোগ্য ভাউচার কার্ড**।
  - পোর্টালে প্যাকেজ প্রাইস ও স্পিড শো/হাইড অপশন, **bKash / Nagad / Rocket** পেমেন্ট নম্বর সেটআপ এবং লাইভ অর্ডার অ্যাপ্রুভ/রিজেক্ট সিস্টেম।
  - **ফ্রি ট্রায়াল:** নির্দিষ্ট মিনিটের ফ্রি ট্রায়াল ও MAC ভিত্তিক ডেইলি লিমিট।
- **Whitelist / IoT, Anti-VPN ও Allowlist / DNS পেজ:**
  - **Whitelist / IoT:** CCTV, স্মার্ট টিভি বা VIP ডিভাইসের MAC স্থায়ীভাবে বাইপাস + **One-Time Admin Auto-Whitelist Reset**।
  - **Anti-VPN & Blacklist:** WireGuard, OpenVPN, L2TP, PPTP, Shadowsocks, Private Relay ও DoH ব্লক এবং অটো-ব্ল্যাকলিস্ট অন/অফ অপশন।
  - **আলাদা Allowlist / DNS পেজ:** প্রাইভেট DNS (AdGuard, NextDNS ইত্যাদি) এবং Walled Garden ডোমেইন (যেমন `*.bka.sh`, `*.firebaseio.com`) সহজেই `*.` সহ অ্যাড ও ডিলিট করা যায়।
- **Telegram অ্যালার্ট ও ক্লাউড কন্ট্রোল (`admin.php`):**
  - নতুন ডিভাইস কানেক্ট হলে এবং নতুন অর্ডার এলে **Telegram Bot**-এ সাথে সাথে প্রফেশনাল নোটিফিকেশন যায় (Local + Firebase Master Bot সাপোর্ট)।
  - **Firebase License কন্ট্রোল (`admin.php`):** রিমোট অ্যাপ্রুভাল, মেয়াদ নিয়ন্ত্রণ এবং মাস্টার টেলিগ্রাম অন/অফ।
- **২৪/৭ নন-স্টপ স্ট্যাবিলিটি (v1.0.1):**
  - Wi-Fi ড্রাইভার টাস্ক থেকে লক-ফ্রি প্যাকেট রিলে আলাদা করা, LRU ক্যাশ ক্লিনিং, ১২ KB TLS টাস্ক স্ট্যাক এবং স্মার্ট Wi-Fi রিকানেক্ট—যাতে দীর্ঘ সময় চললেও ESP32 হ্যাং না হয়।

---

### ২. কোন কোন ESP32 বোর্ডে সাপোর্ট করবে?

| বোর্ড / চিপ মডেল | সাপোর্ট স্ট্যাটাস | ফ্ল্যাশ ও র‍্যাম নোট | অটো LED ও BOOT পিন |
| :--- | :---: | :--- | :--- |
| **HW-394 ESP32 DevKit V1 (30-Pin Type-C, `ESP32-WROOM-32D`)** | **সবচেয়ে সেরা / প্রাইমারি** | 4 MB Flash, 520 KB SRAM (No PSRAM), CH340C | LED: `GPIO2` · BOOT: `GPIO0` |
| **Classic ESP32** *(DevKit V1, NodeMCU-32S, WROOM-32/32E/32U, WROVER)* | **সম্পূর্ণ সাপোর্টেড** | কমপক্ষে 4 MB Flash লাগবে | LED: `GPIO2` · BOOT: `GPIO0` |
| **ESP32-S3** *(DevKitC-1, 4MB/8MB/16MB)* | **সাপোর্টেড** | বোর্ড হিসেবে `ESP32S3 Dev Module` সিলেক্ট করুন | LED: `GPIO2` · BOOT: `GPIO0` |
| **ESP32-C3** *(DevKitM-1 / SuperMini, ≥ 4 MB)* | **সাপোর্টেড** | RISC-V চিপ, Core 2.x/3.x+ | LED: `GPIO8` · BOOT: `GPIO9` |
| **ESP32-C6 / ESP32-S2** *(≥ 4 MB Flash)* | **সাপোর্টেড** | C6-এর জন্য Core 3.x+ ব্যবহার করুন | S2: `GPIO15/0` · C6: `GPIO15/9` |
| **ESP32-H2 / ESP8266** | **সাপোর্ট করে না** | H2-তে Wi-Fi নেই; ESP8266-এ RAM/SDK যথেষ্ট নয় | — |

> **পাওয়ার সতর্কতা:** বোর্ডটি সবসময় ভালো মানের **5V 1A–2A USB Type-C** অ্যাডাপ্টার অথবা `VIN` পিনে **5V–9V** দিয়ে চালাবেন। `VIN`-এ একটানা **12V** দেবেন না, এতে `AMS1117-3.3` গরম হয়ে রিবুট হতে পারে।

---

### ৩. ফ্ল্যাশ করার আগে Configuration যেভাবে করবেন

1. **ওয়েব স্টুডিও থেকে:** অ্যাপের **Configure** ট্যাবে গিয়ে Portal Title, Hotspot SSID (`TASRIF WIFI ZONE`), Main Router SSID/Password, bKash/Nagad/Rocket নম্বর, Admin পাসওয়ার্ড এবং IoT Whitelist দিয়ে **Download .zip** করুন।
2. **কোড থেকে (`TasrifWifiHotspot/config.h`):** চাইলে ডাউনলোড করা ZIP-এর `config.h` ফাইল (অবশ্যই **UTF-8** ফরম্যাটে সেভ রাখবেন) এডিট করে নিচের ডিফল্টগুলো পরিবর্তন করতে পারেন:
   - `HS_PORTAL_TITLE_DEFAULT`, `HS_AP_SSID_DEFAULT`, `HS_STA_SSID_DEFAULT`, `HS_STA_PASS_DEFAULT`
   - `HS_STA_IP_STR_DEFAULT` (ডিফল্ট `192.168.1.50`), `HS_STA_GW_STR_DEFAULT` (ডিফল্ট `192.168.1.1`)
   - `HS_BKASH_DEFAULT`, `HS_NAGAD_DEFAULT`, `HS_ROCKET_DEFAULT`, `HS_INITIAL_ADMIN_PASS`

---

### ৪. যেভাবে ফ্ল্যাশ (Upload) করবেন

#### পদ্ধতি A: Arduino IDE ব্যবহার করে
1. পিসিতে COM পোর্ট না পেলে **WCH CH341SER** ড্রাইভার ইন্সটল করুন এবং ভালো মানের **Type-C ডাটা কেবল** ব্যবহার করুন।
2. Boards Manager থেকে **ESP32 by Espressif Systems** (**`v2.0.14+`** অথবা **`v3.0.x / v3.1.x+`**) ইন্সটল করুন।
3. Library Manager থেকে **`ArduinoJson`** (by Benoit Blanchon, **v6.x অথবা v7.x**) ইন্সটল করুন।
4. ZIP ফাইল Extract করে `TasrifWifiHotspot/TasrifWifiHotspot.ino` ওপেন করুন।
5. **Tools** মেনু থেকে নিচের সেটিংস সিলেক্ট করুন:
   | সেটিংস | যে ভ্যালু দেবেন |
   | :--- | :--- |
   | **Board** | `ESP32 Dev Module` *(অথবা আপনার S3/C3/C6 বোর্ড)* |
   | **Flash Mode** | `DIO` |
   | **Flash Size** | `4MB (32Mb)` |
   | **Flash Frequency** | `80MHz` |
   | **Partition Scheme** | `Huge APP (3MB No OTA/1MB SPIFFS)` |
   | **PSRAM** | `Disabled` *(যদি বোর্ডে PSRAM না থাকে)* |
   | **CPU Frequency** | `240MHz (WiFi/BT)` |
   | **Upload Speed** | `460800` *(ফেইল করলে `115200` দিন)* |
6. **Upload** বাটনে ক্লিক করুন। *(যদি `Connecting.....` এ আটকে থাকে, তবে বোর্ডের **BOOT** বাটন ১–২ সেকেন্ড চেপে ধরুন।)*
7. Serial Monitor (`115200 baud`) ওপেন করে `LittleFS mounted`, `[AP]`, `[DHCP]` এবং `WebServer listening on port 80` লেখা এসেছে কিনা নিশ্চিত করুন।

#### পদ্ধতি B: PlatformIO (VS Code)
1. Extract করা `TasrifWifiHotspot/` ফোল্ডারটি VS Code-এ ওপেন করুন (রেডিমেড `platformio.ini` দেওয়া আছে)।
2. টার্মিনালে নিচের কমান্ড চালান:
   ```bash
   pio run -t upload
   pio device monitor -b 115200
   ```

---

### ৫. ESP Admin-এ গিয়ে Main Router Connect ও IP Setup করবেন যেভাবে

1. ESP32-তে পাওয়ার দিন এবং আপনার ফোন/পিসির Wi-Fi দিয়ে **`TASRIF WIFI ZONE`** নেটওয়ার্কে কানেক্ট করুন (পাসওয়ার্ড ছাড়াই কানেক্ট হবে)।
2. ব্রাউজারে যান: **`http://192.168.4.1/admin`**
3. প্রথমবার ঢুকলে কমপক্ষে ৬ অক্ষরের **Admin Password** সেট করে লগইন করুন।
4. সাইডবার থেকে **`Wi-Fi Scan / Bridge`** ট্যাবে যান:
   - **`Scan Wi-Fi`** বাটনে ক্লিক করে আপনার **2.4 GHz Main Router SSID** সিলেক্ট করুন *(ESP32 শুধু 2.4 GHz সাপোর্ট করে, 5 GHz নয়)*।
   - Main Router-এর **Wi-Fi Password** দিন।
   - আপনার মেইন রাউটারের সাবনেট অনুযায়ী IP বসান:
     - **যদি মেইন রাউটারের IP `192.168.1.1` হয়:**  
       - **ESP32 Static IP:** `192.168.1.50` *(রাউটারের সাবনেটের ফ্রি একটি IP, `.100–.200` রেঞ্জের বাইরে)*  
       - **Main Router Gateway IP:** `192.168.1.1`  
       - **Upstream DNS:** `8.8.8.8`
     - **যদি মেইন রাউটারের IP `192.168.0.1` হয়:**  
       - **ESP32 Static IP:** `192.168.0.50`  
       - **Main Router Gateway IP:** `192.168.0.1`  
       - **Upstream DNS:** `8.8.8.8`
   - **`DHCP Takeover`** ও **`Strict Internet Block`** অপশন দুটি টিক দিয়ে **`Save & Connect Bridge`** চাপুন।
5. কানেক্ট হলে বোর্ডের **নীল `D2` LED (`GPIO2`)** একটানা জ্বলে থাকবে। এরপর মেইন রাউটার Wi-Fi থেকেও **`http://192.168.1.50/admin`** (আপনার দেওয়া Static IP) দিয়ে Admin Panel ওপেন করতে পারবেন।

> **মেইন রাউটারে যা চেক করবেন:** **2.4 GHz** অন রাখুন, Channel Width **`20MHz`**, Security **`WPA2-PSK (AES)`** এবং **AP / Client Isolation = OFF** রাখুন।

---

### ৬. DHCP কোথায় OFF করবেন — রাউটারে নাকি ESP-তে? কোনটা সেরা?

| সেটআপ মোড | মেইন রাউটারের DHCP | ESP32 DHCP Takeover | কীভাবে কাজ করবে | কখন ব্যবহার করবেন |
| :--- | :---: | :---: | :--- | :--- |
| **মোড ১: Router DHCP OFF + ESP32 DHCP ON *(সবচেয়ে সেরা ও রেকমেন্ডেড)*** | **OFF** | **ON** (+ Strict Block ON) | মেইন রাউটারে যুক্ত সব নতুন ডিভাইসকে ESP32 নিজেই IP (`.100–.200`) দেয়। **ভাউচার না থাকলে** গেটওয়ে `192.168.1.50` ও DNS `192.168.1.50` পায় (ইন্টারনেট বন্ধ থাকে ও পোর্টাল ভেসে ওঠে)। **ভাউচার/হোয়াইটলিস্ট পেলে** অটো গেটওয়ে `192.168.1.1` পেয়ে **মেইন রাউটারের ফুল স্পিডে** নেট চালায়, আর মেয়াদ শেষ হলেই `DHCPNAK` দিয়ে সাথে সাথে কেটে দেয়! | **Wi-Fi জোন / দোকান / বাসার হটস্পট** যেখানে ফুল রাউটার স্পিড ও জিরো-বাইপাস ভাউচার কন্ট্রোল দরকার |
| **মোড ২: Router DHCP ON + ESP32 SoftAP NAPT** | **ON** | **OFF** | মেইন রাউটারের নিজস্ব ডিভাইসগুলো সাধারণভাবেই চলবে (পোর্টাল আসবে না)। শুধু যারা ESP32-এর নিজস্ব Wi-Fi (`TASRIF WIFI ZONE`, `192.168.4.x`) তে কানেক্ট করবে তাদের কাছেই ক্যাপটিভ পোর্টাল আসবে। | **শুধু টেস্টিং** বা মেইন রাউটারের সেটিংস পরিবর্তন না করে আলাদা হটস্পট দিতে চাইলে |

> **জরুরি সতর্কতা:** কখনোই একই নেটওয়ার্কে **মেইন রাউটারের DHCP এবং ESP32 DHCP Takeover দুটো একসাথে ON রাখবেন না!** মেইন রাউটারের DHCP চালু রাখলে অবশ্যই ESP32-এর **DHCP Takeover** আনচেক (OFF) রাখুন। সেরা পারফরম্যান্সের জন্য **মেইন রাউটারের DHCP OFF করে ESP32 DHCP Takeover ON** রাখাই সবচেয়ে ভালো পদ্ধতি।

---

### ৭. হার্ডওয়্যার বাটন ও LED গাইড

- **নীল `D2` LED (`GPIO2`):** একটানা জ্বললে = রাউটারে কানেক্টেড; ১ সেকেন্ড পরপর ব্লিঙ্ক করলে = রাউটারে রিকানেক্টের চেষ্টা করছে।
- **`BOOT` বাটন (`GPIO0`):**
  - **৫ সেকেন্ড** চেপে ধরে ছাড়লে: শুধু `/config.json` (Wi-Fi ও Admin পাসওয়ার্ড) রিসেট হবে—**ভাউচার ও Whitelist মুছবে না**।
  - **১০ সেকেন্ড** চেপে ধরলে: সম্পূর্ণ **LittleFS Factory Reset** হয়ে ESP32 রিবুট হবে।

</details>
