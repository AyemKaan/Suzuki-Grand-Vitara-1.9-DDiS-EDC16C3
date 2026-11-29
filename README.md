# Suzuki Grand Vitara 1.9 DDiS (F9Q / Bosch EDC16C3-10.25) — ECU Tuning Package & Map Pack

[![ECU](https://img.shields.io/badge/ECU-Bosch_EDC16C3--10.25-0ea5e9?style=for-the-badge)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3)
[![SW](https://img.shields.io/badge/SW-1037382039P500__V50-38bdf8?style=for-the-badge)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3)
[![HW](https://img.shields.io/badge/HW-8200638060-6366f1?style=for-the-badge)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3)
[![Stage 1+](https://img.shields.io/badge/Stage_1+-168_HP_%2F_375_Nm-22c55e?style=for-the-badge)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3/releases)
[![Checksum](https://img.shields.io/badge/Checksum-0xD01FE500_Verified-10b981?style=for-the-badge)](./TECHNICAL_REPORT.md)

Calibrated, road-tested, and byte-verified **Stage 1 / Stage 1+ / 4300 RPM Popcorn Hardcut / A/C 950 RPM Idle / EGR & TVA OFF / N75 Fix** ECU software package and hex map address reference for the **Suzuki Grand Vitara 1.9 DDiS** (`F9Q-B264` 1.9 dCi engine, 5-speed manual, factory 129 HP / 300 Nm).

> **Quick Download:** You can download individual `.bin` files and the Dyno PDF directly from the **[Releases (v1.0.0)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3/releases)** page.

## Vehicle & ECU Specifications

| Parameter | Value |
| :--- | :--- |
| **Vehicle / Engine** | Suzuki Grand Vitara 1.9 DDiS (`F9Q-B264`, 5-speed manual, 4x4) |
| **Stock Output** | 129.2 HP @ 3750 RPM / 300.0 Nm @ 2000 RPM |
| **ECU Hardware** | Bosch `EDC16C3-10.25` — HW: `8200638060` |
| **ECU Software** | SW: `1037382039P500_V50` (`V30_W84`) |
| **Binary Format** | `1,048,576 bytes` (1.00 MB — Kess V2 OBD read/write) |
| **Checksum Rule** | `SumBE32(0x0C0000..0x0FDF7F) == 0xD01FE500` (4-byte checksum at `0x0FDF7C..0x0FDF7F`) |

---

## Dyno Power & Torque Curves

![Suzuki Grand Vitara 1.9 DDiS Dyno Power & Torque Curves](./docs/dyno_curves.png)

| Engine RPM | Stock OEM (Nm / HP) | Stage 1 Popcorn (Nm / HP) | **Stage 1+ Plain (Nm / HP)** | **Stage 1+ Popcorn (Nm / HP)** |
| :---: | :---: | :---: | :---: | :---: |
| **1000** | 132 Nm / 18.8 HP | 132 Nm / 18.8 HP | **133 Nm / 18.9 HP** | **133 Nm / 18.9 HP** |
| **1500** | 222 Nm / 47.4 HP | 245 Nm / 52.3 HP | **250 Nm / 53.4 HP** | **250 Nm / 53.4 HP** |
| **1750** | 275 Nm / 68.5 HP | 315 Nm / 78.5 HP | **325 Nm / 81.0 HP** | **325 Nm / 81.0 HP** |
| **2000** | **300 Nm** / 85.4 HP | **355 Nm** / 101.1 HP | **375 Nm / 106.8 HP** | **375 Nm / 106.8 HP** |
| **2500** | 297 Nm / 105.7 HP | 352 Nm / 125.3 HP | **372 Nm / 132.4 HP** | **372 Nm / 132.4 HP** |
| **3000** | 283 Nm / 120.9 HP | 336 Nm / 143.5 HP | **355 Nm / 151.6 HP** | **355 Nm / 151.6 HP** |
| **3500** | 255 Nm / 127.1 HP | 308 Nm / 153.5 HP | **326 Nm / 162.5 HP** | **326 Nm / 162.5 HP** |
| **3750** | 242 Nm / **129.2 HP** | 292 Nm / 155.9 HP | **308 Nm / 164.4 HP** | **308 Nm / 164.4 HP** |
| **4000** | 220 Nm / 125.3 HP | 268 Nm / 152.6 HP | **285 Nm / 162.3 HP** | **285 Nm / 162.3 HP** |
| **4300** | 196 Nm / 120.0 HP | 268 Nm / **164.1 HP** | **244 Nm / 149.4 HP** | **285 Nm / 174.5 HP** |
| **4305** | 196 Nm / 119.9 HP | **0 Nm (Hardcut)** | **243 Nm / 149.1 HP** | **0 Nm (Hardcut)** |

---

## Included Binaries (All Checksum-Verified)

| File | Output (Est.) | Idle / A/C Idle | Rev Limiter | Checksum (`0x0FDF7C`) | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`original_suzuki_fabrika.bin`** | 129 HP / 300 Nm | 800 RPM (Stock) | 4800 RPM (Stock) | `0xA6A826E2` | Untouched factory reference (factory DPF-off calibration) |
| **`org.bin`** | 129 HP / 300 Nm | 800 RPM (Stock) | 4800 RPM (Stock) | `0xB32F5EFA` | Earlier stock OBD read |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | 800 RPM (Stock) | 4800 RPM (Stock) | `0xC2FA9374` | **With Clutch Sensor** — Stage 1+, EGR/TVA OFF, N75/VNT Protected |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_Klima950_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | **800 / A/C ON: 950 RPM** | 4800 RPM (Stock) | `0xC1CE9248` | **With Clutch Sensor** — Raises idle to 950 RPM when A/C is ON |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_Popcorn_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | 800 RPM (Stock) | **4300 RPM Hardcut** | `0xE402AF30` | **With Clutch Sensor** — Stage 1+ with 4300→4305 RPM Popcorn hardcut |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_Popcorn_Klima950_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | **800 / A/C ON: 950 RPM** | **4300 RPM Hardcut** | `0xE2D6AE04` | **With Clutch Sensor** — Stage 1+ + 4300 RPM Popcorn + A/C-ON 950 RPM idle |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_DebriyajSensorsuz_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | 800 RPM (Stock) | 4800 RPM (Stock) | `0xF2DE4EBA` | **Clutchless (`ConvCD` & Pin 3 OFF)** — For cars with no clutch pedal switch |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_Klima950_DebriyajSensorsuz_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | **800 / A/C ON: 950 RPM** | 4800 RPM (Stock) | `0xF1B24D8E` | **Clutchless (`ConvCD` & Pin 3 OFF)** — Stage 1+ + A/C 950 RPM (no clutch switch) |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_Popcorn_DebriyajSensorsuz_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | 800 RPM (Stock) | **4300 RPM Hardcut** | `0x13E66A76` | **Clutchless (`ConvCD` & Pin 3 OFF)** — Stage 1+ + 4300 RPM Popcorn (no clutch switch) |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_Popcorn_Klima950_DebriyajSensorsuz_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | **800 / A/C ON: 950 RPM** | **4300 RPM Hardcut** | `0x12BA694A` | **Clutchless (`ConvCD` & Pin 3 OFF)** — Stage 1+ + 4300 RPM Popcorn + A/C 950 RPM (no clutch switch) |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_LaunchControl_Popcorn_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | 800 RPM (Stock) | **2750 Launch + 4300 Pop** | `0x409733AA` | Stage 1+ with Speed-Based 2750 RPM Launch (`0–5 km/h`) + 4300 RPM Popcorn *(requires working VSS signal)* |
| **`Suzuki_Grand_Vitara_Stage1_PLUS_LaunchControl_Popcorn_Klima950_EGR_N75_OK.bin`** | **~168 HP / 375 Nm** | **800 / A/C ON: 950 RPM** | **2750 Launch + 4300 Pop** | `0x3F6B327E` | Stage 1+ with 2750 RPM Launch (`0–5 km/h`) + 4300 RPM Popcorn + A/C 950 RPM *(requires working VSS signal)* |
| **`Suzuki_Grand_Vitara_Stage1_Popcorn_EGR_N75_OK.bin`** | ~158 HP / 355 Nm | 800 RPM (Stock) | **4300 RPM Hardcut** | `0xFE0FB386` | Mild Stage 1 with 4300 RPM Popcorn hardcut |
---

## Key Calibration Highlights

- **N75 / VNT Protection & Boost Limp-Mode Fix:**
  - Startup delay timers (`0x0F0788..0x0F078D` = `150, 100, 700`), PID regulator windows (`0x0EF7EE..0x0EF8FD`), and VNT base maps are **100% factory stock** for immediate startup vacuum and safe high-RPM boost bleed.
  - Minimum duty cycle (`PCR_rMin_CUR` `0x0EFAD4`, `PCR_rMin_C` `0x0EFFD4`, `PCR_rDflVal` `0x0F06FE`) restored to factory `410` (`5%`) so VNT vanes never lock at high duty.
  - Boost deviation (`P0243`) and N75 circuit (`P0033`/`P0034` — `BPACD`) DTC fault classes and `DSM_InhDfp` turbo-cut inhibitions (`0x0CC6BC..0x0CC6E0`, `0x0CC9C2..0x0CC9D8`) disabled (`0x00`) to prevent nuisance turbo limp-mode while widening deviation bounds (`PCR_pDvtMax/Min`) to `±650 mbar` / `750 mbar`.
- **Complete EGR & TVA (`P0638`) Delete:**
  - All 4 EGR hysteresis curves (`0x0C6F18`, `0x0C7008`, `0x0C7084`, `0x0C70BE`) zeroed; open-loop EGR maps (`0x0C69B2`, `0x0C6BF6`) set to `8192` (`0%` duty).
  - EGR, TVA (`P0638`), shared 5V Line 2 (`P0651` — `0x0CB740`, `0x0CCB51..0x0CCB66`), A/C circuit (`P0645`/`P0530` — `0x0CB3F0..0x0CB3FF`, `0x0CC5EC..0x0CC5F9`), and VSS speed plausibility (`P0500` — `0x0CB780..0x0CB787`, `0x0CCBCF..0x0CCBFA`) limp-mode turbo/torque cuts zeroed (`0x00`), plus hair-trigger `0.10 s` brake–accelerator cut (`0x0C11F1 = 0`) disabled.
- **Engine-Safe Stage 1+ Calibration (~168 HP / 375 Nm) — With Clutch Sensor & Clutchless Variants:**
  - Soft low-RPM ramp (`1000–1500 RPM`) to protect `F9Q` conrod bearings and dual-mass flywheel; `375 Nm` peak from `2000–2250 RPM`, crisp mid-throttle Driver Wish (`0x0C11F8`), and low-RPM VNT pre-control spool enhancement (`0x0EFDD6`, `0x0EFECA`, `0x0F00CA` at `1000–2250 RPM`).
  - Inner engine torque limiter (`EngPrt_trqNLim_CUR` at `0x0D40F0`) raised from `400 Nm` to `440 Nm` (`415 Nm` on Stage 1), overheat quantity caps (`0x0D4158`, `0x0D42A0`) raised to `75.0 mm³/str`, and `NM2IQ` (`FMTC_trq2qBas_MAP` at `0x0D628A`) inner-torque axis extended up to `410 Nm` (`395 Nm` on Stage 1) for linear, unclipped fuel delivery.
  - Gearbox master input torque limit (`Gearbx_trqInMax_C` at `0x0D7820`) raised from stock `335 Nm` to `385 Nm` (`360 Nm` on Stage 1), with 1st gear (`0x0D7842`) at `365 Nm` (`350 Nm` on Stage 1) and gears 2–5 at `385 Nm`.
  - Dedicated **`DebriyajSensorsuz` (`Clutchless`)** variants disconnect hardware clutch Pin 3 (`ConvCD_numDioIn_C = 0` at `0x0C1193`), lock positive debounce (`ConvCD_tiDebPos_C = 0xFFFF` at `0x0CA496`), disable all gearshift plausibility & `P0830` inhibitions (`0x0CA490..0x0CA4A7`, `0x0CB4A0..0x0CB4A3`, `0x0CC742..0x0CC747`), and keep N75 boost active down to `1.0 mm³/str` (`0x0F0672`, `0x0F06C6`).
  - Peak boost raised conservatively from `1.51 bar` to `1.55 bar` (`2550 mbar`) mid-range, tapering to `1.38 bar` at `4000+ RPM` to protect the Garrett `GT1749V` shaft, with unclipped low-RPM spool limiters (`0x0ED2AA`, `0x0EC326..0x0EC522`, `SVBL = 2700 mbar`).
  - Factory `1600 bar` peak rail pressure ceiling is **never exceeded**; clean smoke-free `1.10 Lambda` (`15.95:1 AFR`) and `+1.0°..+1.4°` full-load SOI advance.
- **4300 RPM Popcorn Hardcut (`Popcorn` variants):**
  - Synchronized `4300 -> 4305 RPM` (`5 RPM` step) zero-torque fuel cut across Torque Limiters `0x0D3358`, `0x0D403C`, and Driver Wish `0x0C11F8`.
- **A/C-ON 950 RPM Idle (`Klima950` variants):**
  - Only `ACCtl_nMin_CUR` (`0x0C1828..0x0C182F`) is raised from `800` to `950 RPM`. When A/C is OFF, idle stays at factory `800 RPM`. Undershoot compressor shutoff (`0x0C17A2`) remains factory `[780, 750] RPM` for uninterrupted cooling at idle.

---

## Documentation & Dyno Report

- **[TECHNICAL_REPORT.md](./TECHNICAL_REPORT.md)** — Full technical documentation, WinOLS hex map addresses, torque/power table, and byte-level audit changelog.
- **[Suzuki_Grand_Vitara_1.9_DDiS_Dyno_Curve_and_Report.pdf](./Suzuki_Grand_Vitara_1.9_DDiS_Dyno_Curve_and_Report.pdf)** — 2-page Dyno HP/Nm curves & calibration summary PDF report.

---

## Compatible Hardware, Software, Tools & Solved DTC Reference

- **Vehicle & Engine Codes:** Suzuki Grand Vitara JT 1.9 DDiS (2005–2015), Renault `F9Q`, `F9Q-B264`, `F9Q 264`, `1.9 dCi`, Garrett `GT1749V` VNT Turbo, Bosch `CP3` High-Pressure Fuel Pump.
- **Bosch & OEM ECU Numbers:** Bosch `EDC16C3`, `EDC16C3-10.25`, `EDC16C39`, SW `1037382039`, `382039`, `1037382039P500_V50`, `V30_W84`, HW `8200638060`.
- **Solved DTC / Fault Codes:**
  - **Turbo / N75 / Boost Control (`PCR` & `BPACD`):** `P0243` (Turbocharger Wastegate/VNT Solenoid A / Boost Pressure Control Deviation), `P0033` (Turbo Charger Bypass Valve Control Circuit), `P0034` (Turbo Charger Bypass Valve Control Circuit Low).
  - **EGR System (`EGRCD`):** `P0400`, `P0401`, `P0402`, `P0403`, `P0409`, `P0486`, `P0487`, `P0489`, `P0490`, `P2141`, `P2142`, `P2413`.
  - **Throttle Valve Actuator (`TVA`):** `P0638` (Throttle Actuator Control Range/Performance Bank 1).
- **Compatible Flash Tools (1.00 MB / 1,048,576 Bytes Read/Write):** Alientech `Kess V2` (OBD), `K-TAG` (BDM), `MPPS`, `Galletto FGTech`, `PCMflash`, `WinOLS` map pack / Damos reference.

---

> **Disclaimer:** These binaries are calibrated strictly for **Suzuki Grand Vitara 1.9 DDiS** vehicles matching **SW `1037382039P500_V50` / HW `8200638060`** (`Bosch EDC16C3-10.25`). Always take a full backup of your vehicle's original ECU flash before writing. Use at your own risk; off-road / motorsport use where applicable.
