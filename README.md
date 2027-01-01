![APEX DRIVE Banner](assets/apex_drive_banner.jpg)

# APEX DRIVE

[![TSDZ2 Compatible](https://img.shields.io/badge/Hardware-Tongsheng_TSDZ2-00F2FE?style=for-the-badge&logo=bicycle&logoColor=black)](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1)
[![OSF Firmware](https://img.shields.io/badge/Firmware-OSF_v20.1C-39FF14?style=for-the-badge&logo=microchip&logoColor=black)](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1)
[![Display EKD01](https://img.shields.io/badge/Display-Varstrom_EKD01--TB-00D1FF?style=for-the-badge&logo=bluetooth&logoColor=black)](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1)
[![Platform Android](https://img.shields.io/badge/Platform-Android_13+-white?style=for-the-badge&logo=android&logoColor=3DDC84)](https://developer.android.com)
[![Privacy Zero Data](https://img.shields.io/badge/Privacy-100%25_Offline_%7C_Zero_Data-00F2FE?style=for-the-badge&logo=shield&logoColor=black)](PRIVACY.md)
[![EU AI Act](https://img.shields.io/badge/EU_AI_Act-Transparent_%7C_Compliant-39FF14?style=for-the-badge&logo=europeanunion&logoColor=black)](AI_DISCLOSURE.md)
[![License Freeware](https://img.shields.io/badge/License-Proprietary_%7C_Freeware-FF007F?style=for-the-badge)](LICENSE)
[![Support Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/j4ckp0t85)
[![Donate PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=ZDARGHTS7LUDA&no_recurring=1&currency_code=EUR)

**APEX DRIVE** is the ultimate Android companion application for e-bikes powered by the Tongsheng TSDZ2 Mid-Drive Motor and Varstrom EKD01 display.

Designed with a sleek, cyberpunk-inspired Obsidian dashboard, APEX DRIVE completely replaces the need for the official app, offering direct Bluetooth control, smart autonomous riding features, and transparent telemetry. Values that are not exposed by the EKD01 BLE protocol are clearly treated as estimates, not as direct sensor readings.

---

## ☕ Support the Project

APEX DRIVE is provided **free of charge** (Freeware) for the e-bike community. There are no paywalls, in-app purchases, subscriptions, or ads.

If you enjoy the app and want to support ongoing development, optimizations, and new features, tips and donations are greatly appreciated!

| Platform | Link | Description |
| :--- | :--- | :--- |
| ☕ **Ko-fi** | [![Ko-fi](https://img.shields.io/badge/Support_via-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/j4ckp0t85) | Send a one-time tip or buy a coffee via [ko-fi.com/j4ckp0t85](https://ko-fi.com/j4ckp0t85) |
| 💳 **PayPal** | [![PayPal](https://img.shields.io/badge/Donate_with-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=ZDARGHTS7LUDA&no_recurring=1&currency_code=EUR) | Direct donation via [PayPal (EUR)](https://www.paypal.com/donate/?business=ZDARGHTS7LUDA&no_recurring=1&currency_code=EUR) |

---

## ⚠️ Important Notes & Firmware Requirements

Before using APEX DRIVE, please carefully review the following requirements and operational notes:

1. **Designed Exclusively for emmebrusa OSF Firmware**:
   APEX DRIVE is specifically engineered as an extension for the [emmebrusa Open Source Firmware (OSF)](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1). The app relies on custom commands and protocol behavior unique to this modified firmware. **Using APEX DRIVE with stock TSDZ2 firmware or with this display paired to any other motor model is essentially useless.**

2. **BLE & Firmware Telemetry Limitations**:
   Due to hardware and protocol boundaries on current OSF over Bluetooth Low Energy:
   * **Speed, battery %, assist level and light state are read from EKD01 BLE telemetry.**
   * **Motor Watts** comes from controller-derived electrical battery power when a fresh compatible patched N22 power extension is received. On stock or SOC-only displays it remains a road-load estimate; if an active extension becomes stale, it is marked unavailable and the displayed value is zero.
   * **Extended Hardware Telemetry (`0x060A`)**: When paired with the extended N22 patch and motor firmware built with `EKD01_EXTENDED_TELEMETRY=1`, APEX DRIVE also receives live hardware **Cadence (RPM)**, **Rider Power (W)**, **Load Battery Voltage (0.1 V)**, **Measured Battery Current (0.1 A)**, **Active OSF Mode & Flags** (auto-syncing at boot and fail-safing Cruise Mode), **PWM Duty (%)**, **Motor ERPS**, **Pedal Torque Delta**, **Consumed Wh**, and **Optional Motor Temp** (`0xFF` when no sensor is wired). On stock, SOC-only, or Power-v2-only displays, Rider Watts, Cadence RPM, Voltage/Current, and Temperature remain road-load estimates/derived values.
   * **Thermal values are not hardware temperature readings** on firmware profiles where the TSDZ2 temperature sensor path is disabled (`0xFF` / not wired); they are computed indicators for UI continuity and should not be used as the only thermal-protection source.
   * **Startup Assist Program Identification**: Without the `0x060A` extended telemetry, the app cannot read which assist program is active upon motor boot — therefore, **Auto Assist must NOT be enabled if your default startup program is CRUISE MODE** on non-extended setups. With `0x060A`, APEX DRIVE automatically detects `CRUISE_MODE` and disengages Auto Assist safely.

3. **Stationary Execution Only**:
   Changing assist programs or sending macro configuration commands is **only permitted when the bike is stationary (0 km/h)** to ensure safety and proper state synchronization.

4. **Startup & Program Switching Delay**:
   As recommended by emmebrusa, always **wait a few seconds** after turning on the motor or after deploying a new assist program before you start riding/pedaling. To prevent the OSF firmware's diagnostic display values from being interpreted as BLE speed, configure the firmware with **Auto display data with lights on disabled**, **Number of data displayed at lights on set to 0**, and **Data display on startup disabled/None (0)**. The first two settings prevent the automatic diagnostic cycle triggered by the light-button sequence used when applying programs; the startup setting is separate and is required to suppress the boot-time diagnostic value. Setting the number of displayed data to 0 alone is not sufficient on all OSF builds. These settings do not disable manual parameter or sensor-calibration screens, so APEX DRIVE must still treat incoming telemetry as untrusted during firmware transitions.

5. **Smartphone Mount & Pitch Sensor Calibration**:
   Since **Auto Assist** relies on smartphone sensors (accelerometer, gyroscope, barometric sensor) for slope and incline detection:
   * The smartphone **must be securely fixed to a handlebar phone mount** while riding.
   * Before using Auto Assist, perform a **pitch sensor calibration in the Settings tab while stationary on level ground (0° slope)** to ensure accurate slope readings and correct pilot behavior.

---

## ⚡ Key Features

### 🤖 Smart "AUTO" Assist Pilot
Say goodbye to constantly adjusting your assist levels. APEX DRIVE's intelligent Auto-Pilot continuously monitors your environment and riding style to seamlessly shift gears for you:
* **Slope & Incline Sensing**: Detects hills in real-time using Barometric and Pitch sensor fusion, automatically ramping up power when you climb and saving battery on descents.
* **Cadence Strain Recovery**: Senses when you're grinding at a low cadence on a steep hill and provides an instant torque boost.
* **Adaptive Presets**: Choose your riding style—from **ECO PRO** (maximizing range) to **BALANCED** (everyday commutes), **DYNAMIC eMTB** (aggressive torque for trail riding), or **HAMMER** (maximum power performance with Level 3 base and automatic thermal degradation).
* **Configurable Decision Reactivity**: Choose between two physical response behaviors directly in Settings:
  * **⚡ FAST / REACTIVE (Default)**: Engineered for instantaneous ramp and climb assistance
  * **🛡️ SMOOTH / RELAXED**: Engineered for steady, relaxed cruising with maximum bump and vibration suppression
* **Battery Guardian & Thermal Protection**: Automatically dials back power if your battery is critically low (≤15%) or if the motor temperature gets too hot (≥60°C, auto-degrading HAMMER mode to ECO CONSERVATIVE).

### 📈 Professional Telemetry & Crash-Proof Logging
Turn your smartphone into a high-performance bike computer.
* **Live Cockpit**: A 60fps hardware-accelerated dashboard displaying EKD01 telemetry, controller-derived electrical Motor Watts when available, and modeled Rider Watts, Cadence RPM and temperature indicators.
* **Disk-Streaming Logger**: Every second of your ride is logged into a CSV file. The system is 100% crash-proof—if your phone dies, zero data is lost.
* **Post-Ride Analytics**: Export your ride data to view motor/rider power trends, thermal indicators, and battery discharge curves. Motor power provenance is included in current recordings. You can use the companion application [APEX Telemetry](https://github.com/j4ckp0t85/apex-telemetry) on Windows to directly sync, import, and visualize recorded telemetry sessions.

### USB telemetry publishing

> **Current release limitation: [APEX Telemetry](https://github.com/j4ckp0t85/apex-telemetry) direct phone synchronization is supported on Windows only.**

Completed connection sessions are copied automatically to `Download/ApexDrive/Telemetry/` on the phone. The CSV and its `.ready.json` manifest are written and verified before they become visible over USB. A failed copy remains retryable and never removes the private recording.

Current telemetry CSVs append `GPS_Latitude`, `GPS_Longitude`, `Motor_Power_Source`, `Motor_Power_Age_ms`, and the 9 Extended Hardware Telemetry columns (`Extended_Source`, `Extended_Age_ms`, `OSF_Riding_Mode`, `OSF_Flags`, `PWM_Duty_Pct`, `Motor_ERPS`, `Pedal_Torque_Delta`, `Controller_Wh_Session`, `Controller_Wh_Total`) for a total of 31 columns. Sources are `controller_electrical` / `controller_hardware`, `estimated`, and `unavailable`; an unavailable value is zero, not a confirmed zero-power measurement. Each sample includes the latest phone GPS coordinates when the fix is at most 10 seconds old; unavailable coordinates are written as literal `null` values. GPS recording works independently of Auto Assist. Historical 18-, 20-, and 22-column files remain supported during import and recovery.

To sync from APEX Telemetry on Windows:

1. Unlock the phone and choose **File transfer / Android Auto** from the USB notification.
2. Do not use **Photo transfer (PTP)**. If Windows shows only `DCIM` and `Pictures`, switch USB mode; those folders do not expose telemetry files.
3. If Device Manager shows an **MTP device** with a yellow question mark, install the driver manually: **Update driver** → **Browse my computer for drivers** → **Let me pick from a list of available drivers** → **Portable Devices** → **MTP USB Device**.
4. Keep the phone unlocked while Electron finds the phone and starts synchronization. USB debugging and ADB are not required.

The Electron sync is Windows-only in the current release because it uses the Windows Portable Devices (WPD) API. macOS and Linux support is technically possible, but requires separate native MTP adapters exposing device discovery, folder enumeration, streamed read, cancellation, timeout, and disconnect handling. It would also require per-platform binaries, architecture-specific packaging, permissions/driver setup, and physical-device validation. The Android publisher itself is platform-independent.

### 🎛️ Live OSF Configuration & Macro Engine
Take full control over the Open Source Firmware (OSF) directly from your screen.
* **OSF Program Automation**: Switch between 15 built-in modes (e.g., Street/Off-Road Mode, Cruise Mode, eMTB Assist) with a single tap. APEX DRIVE automatically handles the complex sequence of button presses on the display for you. With the matching experimental N22 display patch and motor firmware, programs are sent directly to the motor without light sequences and confirmed by its telemetry; otherwise the light sequence is used.
* **Dynamic .INI Profile Import**: It is highly important to import your specific motor profile (`.ini` file). This file is derived directly from the Java Configurator of the [emmebrusa OSF](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1). Importing it calibrates road-load physics, assist ratios, battery limits, and range estimation. It improves modeled values but does not turn estimates into direct controller measurements. You can also use the companion Windows tool [APEX Importer](https://github.com/j4ckp0t85/apex-importer.git) to seamlessly transfer and import configuration files produced with the TSDZ2 emmebrusa configurator directly to APEX Drive via USB.

### USB configuration import from Windows

APEX Drive can receive profiles from the **[APEX Importer](https://github.com/j4ckp0t85/apex-importer.git)** Windows companion without manually locating an INI on the phone. A Windows companion is necessary: a phone in ordinary USB file-transfer mode cannot browse the laptop's configurator directory.

1. Start APEX Importer on Windows, select the configurator directory (or `JavaConfigurator.jar`), and unlock the connected phone in **File transfer / Android Auto** mode. The companion lists INIs from `experimental settings`, newest first, with the newest selected.
2. Select the phone's **internal storage**. Prepare its inbox with APEX Importer, or create `Download/ApexDrive/Imports` in the Android folder picker.
3. On the phone, tap **USB CONFIGURATION IMPORT** on the disconnected connection screen, or use the USB import controls in **Settings**. Grant access specifically to **Internal storage > Download > ApexDrive > Imports** once. No bike connection is needed for setup or importing.
4. Keep APEX Drive open and the phone unlocked, then press **Import** in APEX Importer. Validated profiles use the same persistence, BLE model and UI update path as manual imports. This does **not** flash firmware or automatically send a program to the bike.

The receiver checks the inbox every two seconds while the activity is visible. Transfers received while APEX Drive is closed or backgrounded are processed on its next resume; imports received while the connected bike is moving wait until it stops. Incomplete markers or payloads get at least a minute of retries before rejection, allowing for slow MTP visibility. Windows reports import success only after the phone returns an acknowledgement, not just after copying a file. Use **Disable USB import** to revoke access. Manual INI import remains available.

The companion snapshots the selected INI, sends `apex-<transferId>.ini`, then publishes `apex-<transferId>.ready.json` last. The version-1 manifest includes the original name, byte count (maximum 1 MiB), SHA-256 and UTC timestamp. APEX Drive verifies integrity and recognized INI settings before applying it, persists the profile and transfer receipt together, and writes `apex-<transferId>.result.json` (`imported` or `rejected`). Saved receipts prevent replay after a restart; failed acknowledgement writes are retried without importing twice. Payloads, manifests and results remain in the shared inbox for verification; remove completed batches yourself when no transfer is pending. Only enable the inbox for a trusted computer. No internet access, USB debugging or all-files permission is required.

### 📱 Uninterrupted Background Execution
Keep your phone in your pocket. APEX DRIVE uses advanced foreground services and wake locks to maintain a rock-solid BLE connection and continuous Auto-Pilot operation even when your screen is locked. A persistent lock-screen notification keeps you updated on your speed, current slope, and active assist level.


## 📡 Telemetry: Measurements vs Estimates

APEX DRIVE receives its live data through the EKD01 display BLE protocol. Speed, battery percentage, assist level and light state are read from BLE notifications. With the compatible experimental N22 SOC + power patch and an ApexDrive build containing its decoder, Motor Watts comes from controller-derived electrical battery power. Without the extension it is estimated; if a previously received extension becomes stale, it is unavailable. Rider Watts, Cadence RPM, battery voltage/current and temperature remain estimated or derived.

The motor sends filtered electrical power to N22 over UART in 10 W units. N22 scales and smooths that input, and the patch forwards the processed whole-watt value in reserved BLE payload bytes without using the speed field. Intermediate 1 W steps reflect smoothing, not 1 W instantaneous sensor resolution or accuracy. The patch and compatible decoder are specific to the tested N22 firmware and remain experimental.

A 2026-11-11 recording from one setup contained 474 fresh controller-power samples, 0-191 W, including 176 nonzero values not divisible by 10. The rider reported stopping pedaling during zero-watt periods; 176 zero samples occurred above 1 km/h. This is a useful end-to-end observation, not a calibrated accuracy test or proof of display/app equality. No raw Bluetooth capture was available for that recording. Check CSV provenance when interpreting power; the displayed zero for an unavailable source is not a measurement.
---

## 🚀 Getting Started

1. **Download APK**: Download the latest official `.apk` release from the repository's **Releases** tab.
2. **Mount Your Phone**: Secure your Android device to your handlebars.
3. **Grant Permissions**: Ensure Location, Bluetooth, and Battery Unrestricted permissions are enabled.
4. **Connect via Bluetooth**: Launch APEX DRIVE and tap the radar scan button to instantly connect to your EKD01 display.
5. **Calibrate**: For the best Auto-Pilot experience, calibrate the pitch sensor while parked on a flat surface in the Settings tab.
6. **Ride**: Tap the 🤖 AUTO button, start pedaling, and let APEX DRIVE handle the rest!

---

## 🔒 Required Permissions & System Setup

For APEX DRIVE to function reliably—especially when riding with your phone locked or in a pocket—the following permissions and battery settings must be configured:

* **Nearby Devices / Bluetooth & Location (Precise Location)**:
  * **Why it is needed**: Android requires Location services enabled to scan for nearby Bluetooth Low Energy (BLE) devices. APEX DRIVE also uses GPS for slope cross-validation, sensor auto-calibration, and coordinates in local ride telemetry CSVs.
  * **Setup**: Grant **"Precise Location"** permission and ensure your phone's GPS is enabled.

* **Battery Optimization (Set to "Unrestricted")**:
  * **Why it is needed**: Aggressive Android battery-saving policies (Doze mode) will suspend background Bluetooth communication and stop the Auto-Pilot engine when the screen turns off.
  * **Setup**: Open your phone's *App Info* for APEX DRIVE $\rightarrow$ *Battery* $\rightarrow$ select **"Unrestricted"** (or turn off battery optimizations).
  * *Manufacturer Tips*:
    * **Samsung (One UI)**: Set Battery to *Unrestricted* and ensure the app is excluded from *Sleeping apps*.
    * **Xiaomi / Redmi / POCO (MIUI / HyperOS)**: Enable *Autostart* and set Battery Saver to *No restrictions*.
    * **Huawei / Honor**: Set App Launch to *Manage manually* (enable *Auto-launch* and *Run in background*).
    * **OPPO / Realme / OnePlus**: Enable *Allow background activity* and *Auto-launch*.

* **Notifications**:
  * **Why it is needed**: On Android 13+, notification permission is required to display the persistent lock-screen HUD (live speed, assist level, and gradient) and maintain continuous foreground execution.

---

## 🛡️ Privacy & Zero Data Collection

APEX DRIVE operates strictly under a **100% Offline, Zero-Collection Privacy Model**:
* **No Telemetry or Remote Servers**: The app does **not** include the `INTERNET` permission in its Android Manifest. It is technically impossible for the application to transmit data over the network or track users.
* **Local Storage Only**: All ride logs (CSV files) and custom profiles are stored exclusively on your phone's local private storage and are never uploaded or shared.
* For complete details on GDPR / CCPA compliance and permission usage, read our full [Privacy Policy](PRIVACY.md).

---

## 🇪🇺 EU AI Act & Artificial Intelligence Transparency

In compliance with **Regulation (EU) 2024/1689 (European Union AI Act)**:
* **AI-Assisted Development**: Portions of the codebase, documentation, and technical optimizations for APEX DRIVE were developed with the assistance of Generative AI tools and LLMs under rigorous human oversight, validation, and architectural review.
* **Deterministic Assist Logic**: The in-app "Smart AUTO Assist Pilot" is a **rule-based, deterministic sensor-fusion algorithm** (evaluating pitch, cadence, pressure, and battery thresholds) and does **not** use autonomous deep-learning models or high-risk decision systems.
* For the full compliance declaration and risk assessment, see [AI_DISCLOSURE.md](AI_DISCLOSURE.md).

---

## ⚖️ Legal Disclaimer & Limitation of Liability

* **Road Safety & Distraction**: **Never operate or look at the phone screen while riding.** Interacting with mobile devices in motion is dangerous. The rider bears 100% responsibility for observing all local road traffic laws, speed limits (e.g. 25 km/h EU / 20 mph US), and safety helmet regulations.
* **Hardware & Motor Safety**: APEX DRIVE interfaces with third-party open-source firmware ([emmebrusa OSF](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1)) and hardware (Tongsheng TSDZ2 motor / Varstrom EKD01 display). The developers assume no liability for motor burnout, controller failure, battery degradation, mechanical breakdowns, or warranty invalidation.
* **"AS IS" Warranty Disclaimer**: This application is provided free of charge on an "AS IS" and "AS AVAILABLE" basis without warranties of any kind. Under no circumstances shall the authors or contributors be liable for any direct, indirect, incidental, punitive, or consequential damages (including personal injury, accident, death, or property loss) arising from its use.
* For full legal terms, waiver of liability, and indemnification, please read [DISCLAIMER.md](DISCLAIMER.md).

---

## 📄 License & Distribution Terms

APEX DRIVE is released as **Proprietary Freeware (All Rights Reserved)**.
* **Binary Distribution Only**: The official application is distributed exclusively as pre-compiled binary `.apk` packages via the repository's **Releases** section.
* **Closed Source**: The source code is closed-source and proprietary.
* **Restrictions**: Reverse engineering, decompilation, unauthorized modification, commercial monetization, or redistributing/re-hosting APKs on third-party stores or websites without written consent is strictly prohibited.
* For the full End User License Agreement, read [LICENSE](LICENSE).

---

## 🏷️ Keywords & Search Index

`#tongsheng` `#tsdz2` `#tsdz2-smart-ebike` `#osf` `#open-source-firmware` `#emmebrusa` `#varstrom` `#ekd01` `#ekd01-tb` `#bikego` `#ble` `#bluetooth-low-energy` `#apexdrive` `#auto-assist` `#autopilot` `#ebike` `#mid-drive` `#ebike-telemetry` `#torque-sensor` `#cadence-assist` `#emtb`

*Note: APEX DRIVE is a community-driven project and is not affiliated with Varstrom or Tongsheng.*
