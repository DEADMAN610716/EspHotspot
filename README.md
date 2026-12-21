# Installation & Main Router Setup Guide (`installation-setup.md`)

এই গাইডে ধাপে ধাপে দেখানো হয়েছে কীভাবে **TASRIF WIFI ZONE** আপনার **HW-394 ESP32 DevKit V1 (30-Pin Type-C, ESP32-WROOM-32D N4XX)** বোর্ডে ফ্ল্যাশ করবেন, মেইন রাউটার **`『TASRIF』ᴮᴬᴰʙᴏʏ`** এর সাথে কানেক্ট করবেন এবং **মেইন রাউটার নেটওয়ার্ক** ও **হটস্পট**—দুই জায়গা থেকেই **Admin Panel** এক্সেস করবেন।

---

## 1. Target Hardware Profile (HW-394 Compatibility)

| Component | Specification | Firmware Optimization |
| :--- | :--- | :--- |
| **Board / Model** | `HW-394` ESP32 DevKit V1 (30-Pin Type-C) | `HS_BOARD_MODEL` configured |
| **Module / Chip** | `ESP32-WROOM-32D (N4XX)` / `ESP32-D0WD` | Dual-Core 240 MHz, `520 KB SRAM`, **No PSRAM** |
| **Flash Memory** | `4 MB (32 Mbit)` SPI Flash | `DIO` mode + `Huge APP (3MB No OTA/1MB SPIFFS)` |
| **USB-UART Bridge** | `WCH CH340C` (Type-C) | Upload speed `460800` (fallback `115200`) |
| **Voltage Regulator** | `AMS1117-3.3` (800 mA max) | TX power capped at `WIFI_POWER_17dBm` + **BT off** |
| **Onboard Blue LED (`D2`)** | `GPIO2` (active-HIGH) | Solid = WAN Online, 1s Blink = Retrying WAN |
| **Onboard `BOOT` Button** | `GPIO0` (active-LOW) | Hold **5s** = Config Reset, **10s** = Factory Reset |

> **পাওয়ার সাবধানতা (`AMS1117-3.3`):** বোর্ডটি **5V 1A–2A USB Type-C** অ্যাডাপ্টার অথবা `VIN` পিনে **5V–9V DC** দিয়ে চালান। `VIN` এ একটানা **12V** দিলে AP+STA Wi-Fi লোডে `AMS1117` অতিরিক্ত গরম হয়ে রিস্টার্ট হতে পারে।

---

## 2. Pre-Configured Network Credentials

| Parameter | Value |
| :--- | :--- |
| **Main Router (STA / WAN) SSID** | `『TASRIF』ᴮᴬᴰʙᴏʏ` |
| **Main Router Password** | `SH@TASRIF` |
| **ESP32 Hotspot (AP) SSID** | `TASRIF WIFI ZONE` (Open / No Password) |
| **ESP32 Hotspot Gateway IP** | `192.168.4.1` |
| **Captive Portal URL** | `http://192.168.4.1/` |
| **Admin Panel (from Hotspot)** | `http://192.168.4.1/admin` |
| **Admin Panel (from Main Router LAN)** | `http://<ESP32_STA_IP>/admin` |

> **Unicode SSID Note (`『TASRIF』ᴮᴬᴰʙᴏʏ`):**  
> এই SSID টি UTF-8 ফরম্যাটে **28 bytes** (IEEE 802.11 লিমিট সর্বোচ্চ 32 bytes), তাই এটি ESP32-তে সরাসরি সাপোর্ট করে। Arduino IDE তে `config.h` ফাইলটি **UTF-8 encoding** এ সেভ থাকতে হবে (কোনো অক্ষর পরিবর্তন করবেন না)।

---

## 3. Architecture Overview (কীভাবে কাজ করবে)

```text
[ ISP / Internet ]
       │
[ Main Router: 『TASRIF』ᴮᴬᴰʙᴏʏ ]  (যেমন: 192.168.1.1 অথবা 192.168.0.1)
       │  (Wi-Fi 2.4GHz STA Connection)
       ├──► আপনার নিজের ফোন / PC (Main Router এ কানেক্টেড)
       │         └─ Admin Panel: http://<ESP32_STA_IP>/admin
       │
       └──► [ HW-394 ESP32-WROOM-32D ]  (STA IP: যেমন 192.168.1.42 | AP IP: 192.168.4.1)
                 │  (lwIP NAPT + Per-MAC Firewall + Smart DNS :53 | BT OFF)
                 ├──► Guest Phones / Laptops ("TASRIF WIFI ZONE")
                 │         └─ Captive Portal: http://192.168.4.1/ (Voucher / QR / Order)
                 └──► IoT / CCTV / VIP Devices (MAC Whitelisted)
                           └─ ভাউচার ছাড়াই সরাসরি ফুল ইন্টারনেট
```

> **গুরুত্বপূর্ণ:** ESP32 শুধু **2.4GHz Wi-Fi** সাপোর্ট করে। নিশ্চিত করুন আপনার মেইন রাউটারের **`『TASRIF』ᴮᴬᴰʙᴏʏ`** নেটওয়ার্কটি **2.4GHz** ব্যান্ডে চালু আছে (5GHz-only হলে ESP32 কানেক্ট হবে না)।

---

## 4. Flashing Steps (Arduino IDE ও PlatformIO)

### Option A: Arduino IDE
1. **CH340C ড্রাইভার:** Windows/macOS এ COM পোর্ট না দেখালে **WCH CH341SER** ড্রাইভার ইন্সটল করুন এবং ভালো মানের **USB Type-C data cable** ব্যবহার করুন (charge-only কেবল হলে হবে না)।
2. `TasrifWifiHotspot_ESP32.zip` ডাউনলোড ও Extract করে `TasrifWifiHotspot/TasrifWifiHotspot.ino` ওপেন করুন।
3. **Tools** মেনু থেকে নিচের সেটিংস দিন:
   - **Board:** `ESP32 Dev Module` *(Partition Scheme অপশনটি এখানে থাকে)*
   - **Flash Mode:** `DIO`
   - **Flash Size:** `4MB (32Mb)`
   - **Flash Frequency:** `80MHz`
   - **Partition Scheme:** `Huge APP (3MB No OTA/1MB SPIFFS)`
   - **PSRAM:** `Disabled`
   - **CPU Frequency:** `240MHz (WiFi/BT)`
   - **Upload Speed:** `460800` *(ফ্ল্যাশ ফেইল হলে `115200` দিন)*
4. **Library Manager** থেকে `ArduinoJson` (v6.x অথবা v7.x) ইন্সটল করুন।
5. **Upload** চাপুন (যদি `Connecting.....` এ আটকে থাকে, তবে বোর্ডের **`BOOT`** বাটন ১–২ সেকেন্ড চেপে ধরে রাখুন)।

### Option B: PlatformIO (VS Code)
1. Extract করা `TasrifWifiHotspot/` ফোল্ডারটি VS Code এ ওপেন করুন — প্রজেক্টে রেডিমেড **`platformio.ini`** দেওয়া আছে (`esp32doit-devkit-v1`, `dio`, `huge_app.csv`, `littlefs`, `460800`, `ArduinoJson`)।
2. নিচের কমান্ড চালান অথবা Upload বাটনে ক্লিক করুন:
   ```bash
   pio run -t upload
   pio device monitor -b 115200
   ```

### Expected Serial Monitor Output (`115200 baud`)
```text
=== TASRIF WIFI ZONE — HW-394 ESP32 DevKit V1 (30-Pin Type-C) ===
[SYS] Bluetooth disabled to maximize SRAM for lwIP NAPT.
[FS] LittleFS mounted: ... bytes used
[AP] Hotspot started: 'TASRIF WIFI ZONE' at http://192.168.4.1/ (TX capped for AMS1117-3.3)
[STA] Connecting to upstream Wi-Fi '『TASRIF』ᴮᴬᴰʙᴏʏ' (28 bytes UTF-8)...
[STA] Connected to '『TASRIF』ᴮᴬᴰʙᴏʏ' | WAN IP: 192.168.1.42 | DNS: 192.168.1.1
[ADMIN] From Hotspot AP:   http://192.168.4.1/admin
[ADMIN] From Main Router:  http://192.168.1.42/admin
[NAT] Enabled via ...
[SYS] D2 LED (GPIO2): Solid=Online, Blink=No WAN | BOOT (GPIO0): 5s=Reset Config, 10s=Factory Reset
```

---

## 5. Onboard Blue LED (`D2`) ও `BOOT` বাটনের কাজ

| Hardware | Action / State | Meaning |
| :--- | :--- | :--- |
| **`PWR` LED (Red)** | Solid ON | 3.3V পাওয়ার ঠিক আছে |
| **`D2` LED (Blue, `GPIO2`)** | **Solid ON** | মেইন রাউটারে কানেক্টেড & ইন্টারনেট শেয়ারিং (NAPT) চালু |
| **`D2` LED (Blue, `GPIO2`)** | **1s Slow Blink** | হটস্পট চালু, মেইন রাউটারে রিকানেক্টের চেষ্টা করছে |
| **`D2` LED (Blue, `GPIO2`)** | **Fast Blink** | `BOOT` বাটন চেপে ধরা অবস্থায় রিসেট ফিডব্যাক |
| **`BOOT` (`GPIO0`)** | **5 সেকেন্ড চেপে ধরে ছাড়ুন** | শুধু `/config.json` রিসেট (SSID ও Admin পাসওয়ার্ড রিসেট; Whitelist/Voucher অক্ষত থাকে) |
| **`BOOT` (`GPIO0`)** | **10 সেকেন্ড চেপে ধরুন** | সম্পূর্ণ LittleFS ফরম্যাট (Factory Reset) ও রিবুট |

---

## 6. How to Access the Admin Panel (দুইভাবে)

### পদ্ধতি A: ESP32 Hotspot থেকে (সরাসরি)
1. আপনার ফোনের Wi-Fi থেকে **`TASRIF WIFI ZONE`** নেটওয়ার্কে কানেক্ট করুন।
2. ব্রাউজারে যান: **`http://192.168.4.1/admin`**
3. প্রথমবার ঢুকলে **Initial Admin Setup** স্ক্রিনে নতুন পাসওয়ার্ড (কমপক্ষে ৬ অক্ষর) সেট করুন।

### পদ্ধতি B: Main Router (`『TASRIF』ᴮᴬᴰʙᴏʏ`) থেকে (নিজের বাসা/অফিস Wi-Fi থেকে)
1. ESP32 এর **STA IP** বের করুন:
   - **Serial Monitor (115200 baud)** থেকে `[ADMIN] From Main Router: http://...` লাইনটি দেখুন।
   - অথবা **Main Router Admin Panel** (`http://192.168.1.1` / `http://192.168.0.1`) → **DHCP Client List** এ `esp32-arduino` বা ESP32 এর MAC এর IP দেখুন।
2. ব্রাউজারে যান: **`http://<ESP32_STA_IP>/admin`** (যেমন: `http://192.168.1.42/admin`)।
3. একই Admin পাসওয়ার্ড দিয়ে লগইন করুন। *(সিকিউরিটির জন্য সব API এবং পেজ সেশন কুকি + CSRF টোকেন দিয়ে সুরক্ষিত।)*

---

## 7. Recommended: Main Router এ Static IP (DHCP Reservation) সেট করা

1. মেইন রাউটারের Admin পেজে লগইন করুন (`192.168.1.1` / `192.168.0.1`)।
2. **DHCP Server → Address Reservation** (বা **Static Lease**) সেকশনে যান।
3. ESP32 এর **STA MAC Address** সিলেক্ট করে একটি ফিক্সড IP (যেমন **`192.168.1.200`**) অ্যাসাইন করে Save/Reboot করুন।
4. এরপর থেকে সবসময় মেইন রাউটার নেটওয়ার্ক থেকে **`http://192.168.1.200/admin`** দিলেই Admin Panel ওপেন হবে!

> **নিরাপত্তা নোট:** এই firmware-এ HTTPS/TLS নেই (ESP32 RAM বাঁচানোর জন্য), তাই মেইন রাউটার থেকে সরাসরি **WAN Port Forwarding** করে ইন্টারনেটে ওপেন করবেন না। বাইরে থেকে এক্সেস করতে হলে VPN ব্যবহার করুন।

---

## 8. Main Router এ যেসব সেটিং চেক করবেন

| Setting | Recommended |
| :--- | :--- |
| **Wi-Fi Band** | `2.4GHz` চালু থাকতে হবে (`『TASRIF』ᴮᴬᴰʙᴏʏ`) |
| **Channel Width** | `20MHz` (ESP32 এর সাথে সবচেয়ে স্ট্যাবল কানেকশন দেয়) |
| **Security Mode** | `WPA2-PSK (AES)` — WPA3-only হলে ESP32 কানেক্ট নাও হতে পারে |
| **AP Isolation / Client Isolation** | **Disabled (OFF)** রাখুন, নাহলে মেইন রাউটার থেকে Admin Panel ওপেন হবে না |
| **Power Supply** | HW-394 তে **5V 1A–2A Type-C** অথবা **5V–9V VIN** দিন (12V এড়িয়ে চলুন) |

---

## 9. IoT / CCTV Whitelist Setup

1. Admin Panel এ লগইন করে **Whitelist / IoT** ট্যাবে যান।
2. **Device Name** (যেমন `Main Gate CCTV`) এবং **MAC Address** (`AA:BB:CC:DD:EE:FF`, অটো uppercase হবে) লিখে **+ Add to Whitelist** চাপুন।
3. এটি `/whitelist.json` ফাইলে সেভ হবে এবং রাউটার রিবুট হলেও হারাবে না। ওই ডিভাইস ক্যাপটিভ পোর্টাল বাইপাস করে সরাসরি ইন্টারনেট পাবে।

---

## 10. Troubleshooting

- **COM পোর্ট পাওয়া যাচ্ছে না / Upload ফেইল হচ্ছে:**
  - **WCH CH341SER** ড্রাইভার ইন্সটল আছে কিনা এবং Type-C কেবলটি **data cable** কিনা দেখুন।
  - Upload Speed `460800` থেকে নামিয়ে **`115200`** দিন এবং `Connecting...` এ `BOOT` বাটন চেপে ধরুন।
- **`D2` নীল LED শুধু ব্লিঙ্ক করছে (`NO WAN`):**
  - মেইন রাউটারে **`『TASRIF』ᴮᴬᴰʙᴏʏ`** কি 2.4GHz এবং **WPA2-PSK (AES)**?
  - আগে ভিন্ন SSID সেভ করা থাকলে **`BOOT` বাটন ৫ সেকেন্ড চেপে ধরে ছাড়ুন** — `/config.json` রিসেট হয়ে ডিফল্ট `『TASRIF』ᴮᴬᴰʙᴏʏ` ফিরে আসবে (Whitelist/Vouchers নিরাপদ থাকবে)।
- **ফোন হটস্পটে কানেক্ট করার পর ইন্টারনেট পাচ্ছে না:**
  - Serial Monitor এ `[STA] Connected` এবং `[NAT] Enabled` দেখাচ্ছে কিনা দেখুন।
  - টেস্ট ভাউচার **`DEMO-1001`** দিয়ে লগইন করে দেখুন।
- **মেইন রাউটার থেকে `http://<ESP32_STA_IP>/admin` ওপেন হচ্ছে না:**
  - মেইন রাউটারে **AP Isolation / Client Isolation** বন্ধ (OFF) আছে কিনা দেখুন।
  - `https://` নয়, অবশ্যই **`http://`** দিয়ে ওপেন করুন।
