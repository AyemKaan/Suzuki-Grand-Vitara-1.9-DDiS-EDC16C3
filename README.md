# Suzuki Grand Vitara 1.9 DDiS (F9Q / Bosch EDC16C3-10.25) — Clean `org.bin` ECU Tuning Package & Map Pack

[![ECU](https://img.shields.io/badge/ECU-Bosch_EDC16C3--10.25-0ea5e9?style=for-the-badge)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3)
[![SW](https://img.shields.io/badge/SW-1037382039P500__V50-38bdf8?style=for-the-badge)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3)
[![HW](https://img.shields.io/badge/HW-8200638060-6366f1?style=for-the-badge)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3)
[![Stage 1+](https://img.shields.io/badge/Stage_1+-164--174.5_HP_%2F_375_Nm-22c55e?style=for-the-badge)](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3)
[![Checksum](https://img.shields.io/badge/Checksum-0xD01FE500_Verified-10b981?style=for-the-badge)](./TECHNICAL_REPORT.md)

Clean, byte-verified **Stage 1+ (~164.4 HP @ 3750 RPM / 174.5 HP limiter ceiling @ 4300 RPM / 375 Nm)**, **4300 RPM Popcorn Hardcut**, **EGR OFF**, **Factory-OFF DPF Verified**, **TVA (`P0638`) OFF**, and **±3000 mbar Boost Air-Leak / N75 Shutoff Limp-Mode Fix** calibration built strictly on top of the vehicle's own original OBD read (**`org.bin`**).

> **Legacy Archive Notice:** Earlier `original_suzuki_fabrika.bin`-based binaries and their outdated reports/charts have been removed from this repository (archived locally outside Git) after a full byte-level audit uncovered defects causing stuttering and self-revving (`0x0C11F1 = 0`, low-pedal Driver Wish inflation, lowered `PCR_qGvnrOff/On`, corrupted `ACCD` inhibition list, and steep Lambda/SOI cliffs). None of those defects exist in the clean `org.bin`-based binaries below.

---

## Vehicle & ECU Specifications

| Parameter | Value |
| :--- | :--- |
| **Vehicle / Engine** | Suzuki Grand Vitara 1.9 DDiS (`F9Q-B264`, 5-speed manual, 4x4) |
| **Stock Output** | `129.2 HP` (`PS`) @ `3750 RPM` / `300.0 Nm` @ `2000 RPM` |
| **ECU Hardware** | Bosch `EDC16C3-10.25` — HW: `8200638060` |
| **ECU Software** | SW: `1037382039P500_V50` (`V30_W84`) |
| **Base Calibration** | `org.bin` (`SHA256: 34617d656134b72d56241d06ee3624fc8ffc6533a61010c9d0383d08b5d3ab29`) |
| **Binary Format** | `1,048,576 bytes` (`1.00 MB` — Kess V2 OBD read/write) |
| **Checksum Rule** | `SumBE32(0x0C0000..0x0FDF7F) == 0xD01FE500` (4-byte checksum at `0x0FDF7C..0x0FDF7F`) |

---

## Dyno Power & Torque Curves

![Suzuki Grand Vitara 1.9 DDiS Dyno Power & Torque Curves](./docs/dyno_curves.png)

*Values derived directly from ECU Main Torque Limiter `0x0D3358` using `HP (PS) = Nm × RPM / 7023.5`.*

| Engine RPM | Stock OEM `org.bin` (Nm / HP) | **Stage 1+ Clean Popcorn (Nm / HP)** | Gain (`+Nm / +HP`) |
| :---: | :---: | :---: | :---: |
| **1000** | `132.0 Nm` / `18.8 HP` | **`132.0 Nm` / `18.8 HP`** *(stock)* | `+0.0 Nm` / `+0.0 HP` |
| **1250** | `160.0 Nm` / `28.5 HP` | **`165.0 Nm` / `29.4 HP`** | `+5.0 Nm` / `+0.9 HP` |
| **1500** | `222.0 Nm` / `47.4 HP` | **`245.0 Nm` / `52.3 HP`** | `+23.0 Nm` / `+4.9 HP` |
| **1750** | `275.0 Nm` / `68.5 HP` | **`320.0 Nm` / `79.7 HP`** | `+45.0 Nm` / `+11.2 HP` |
| **2000** | **`300.0 Nm`** / `85.4 HP` | **`375.0 Nm` / `106.8 HP`** | `+75.0 Nm` / `+21.4 HP` |
| **2250** | `299.0 Nm` / `95.8 HP` | **`375.0 Nm` / `120.1 HP`** | `+76.0 Nm` / `+24.3 HP` |
| **2500** | `297.0 Nm` / `105.7 HP` | **`372.0 Nm` / `132.4 HP`** | `+75.0 Nm` / `+26.7 HP` |
| **2750** | `294.0 Nm` / `115.1 HP` | **`366.0 Nm` / `143.3 HP`** | `+72.0 Nm` / `+28.2 HP` |
| **3000** | `283.0 Nm` / `120.9 HP` | **`355.0 Nm` / `151.6 HP`** | `+72.0 Nm` / `+30.7 HP` |
| **3250** | `270.0 Nm` / `124.9 HP` | **`342.0 Nm` / `158.3 HP`** | `+72.0 Nm` / `+33.4 HP` |
| **3500** | `255.0 Nm` / `127.1 HP` | **`326.0 Nm` / `162.5 HP`** | `+71.0 Nm` / `+35.4 HP` |
| **3750** | `242.0 Nm` / **`129.2 HP`** | **`308.0 Nm` / `164.4 HP`** | `+66.0 Nm` / `+35.2 HP` |
| **4000** | `220.0 Nm` / `125.3 HP` | **`285.0 Nm` / `162.3 HP`** | `+65.0 Nm` / `+37.0 HP` |
| **4300** | `196.0 Nm` / `120.0 HP` | **`285.0 Nm` / `174.5 HP`** *(Popcorn ceiling)* | `+89.0 Nm` / `+54.5 HP` |
| **4305** | `195.6 Nm` / `119.9 HP` | **`0.0 Nm` / `0.0 HP` (Hardcut)** | `Popcorn Fuel Cut` |

---

## Active Verified Binaries (Root Directory)

| File | Output / Limiter | Checksum (`0x0FDF7C`) | Diff vs `org.bin` | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **[`Suzuki_Grand_Vitara_org_Stage1_PLUS_Popcorn_EGR_DPF_TVA_LimpFix_CLEAN.bin`](./Suzuki_Grand_Vitara_org_Stage1_PLUS_Popcorn_EGR_DPF_TVA_LimpFix_CLEAN.bin)** | **~168 HP / 375 Nm**<br>**4300 RPM Popcorn** | **`0x1C584B15`** | `3,225 bytes` | **FINAL RECOMMENDED** — `org.bin` base, Stage 1+ + Popcorn, EGR/DPF/TVA (`P0638`) OFF, `±3000 mbar` air-leak & N75 shutoff fix, crisp proportional Driver Wish, 1st `365 Nm` / Reverse `315 Nm` / 2–6th `385 Nm`. |
| **[`Suzuki_Grand_Vitara_org_Stage1_PLUS_Popcorn_EGR_DPF_LimpFix_CLEAN.bin`](./Suzuki_Grand_Vitara_org_Stage1_PLUS_Popcorn_EGR_DPF_LimpFix_CLEAN.bin)** | ~168 HP / 375 Nm<br>4300 RPM Popcorn | `0x7BA5C98B` | `3,086 bytes` | Clean `org.bin` base with TVA active, `±2000 mbar` leak limit, 1st `340 Nm` / Reverse `275 Nm`. |
| **`org.bin`** | 129.2 HP / 300 Nm<br>4800 RPM Stock | `0xB32F5EFA` | `0 bytes` | Vehicle's original OBD read (factory DPF-off + partial EGR-off; completely untouched). |
| **`original_suzuki_fabrika.bin`** | 129.2 HP / 300 Nm<br>4800 RPM Stock | `0xA6A826E2` | `243 bytes` | Untouched Suzuki factory reference binary (factory DPF-off calibration). |

*(All 6 legacy `original_suzuki_fabrika.bin`-based binaries have been removed from this repository; see [TECHNICAL_REPORT.md](./TECHNICAL_REPORT.md#7-legacy-package-audit-removed-legacy-binaries) for the full defect audit. Pre-packaged downloads are also available on the [GitHub Releases](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3/releases) page.)*

---

## Key Calibration Highlights

- **Air-Leak (`±3000 mbar`) & N75 / VNT Shutoff Limp-Mode Fix:**
  - Widened boost deviation thresholds (`PCR_pDvtMax` `0x0F043A` / `PCR_pDvtMin` `0x0F043C`) to **`+3000 / -3000 mbar`** so minor intake/manifold leaks never trip boost-deviation limp mode.
  - Zeroed `P0243` (`DFP 163/164`: `0x0CB67C`, `0x0CB681`, `DSM_InhDfp` `0x0CC9C2..0x0CC9D8`), `P0033 / P0034` (`BPACD` `DFP 25–27`: `0x0CB454..0x0CB45F`, `0x0CC6BC..0x0CC6E0`), `0x0CC9A4..0x0CC9A5`, and cleanly left-shifted `P0651` `DSM_InhDfp` (`0x0CCB51..0x0CCB66`) to strip ONLY `0x1E` & `0x41` N75-cut bytes without corrupting remaining safety flags.
  - All 5 main VNT maps (`0x0EA334..0x0EB33E`), closed-loop PID, `PCR_rMin = 410` (`5%`), `PCR_qGvnrOff/On = 300/350`, `PCR_rGvnrMax*`, `PCR_rDflVal = 410`, and startup delay timers (`150, 100, 700`) remain **100% stock `org.bin`** so VNT vanes never lock and turbo overboost bleeding works normally.
- **Complete EGR, TVA (`P0638`) OFF & Verified Factory-OFF DPF:**
  - Completed `org.bin`'s partial EGR delete by zeroing the 3rd EGR hysteresis curve (`0x0C7008..0x0C7023`) and remaining `P0403` / `P0409` fault classes (`0x0CB503`, `0x0CB504`, `0x0CB509`), while keeping `0x0C69B2`, `0x0C6BF6`, and `0x0C6EE4` untouched.
  - Disabled all 6 `TVA` (`P0638`) fault paths (`DFP 218..223` at `0x0CB758..0x0CB76C`) and their 36-byte `DSM_InhDfp` turbo/torque limp block (`0x0CCB92..0x0CCBB5`).
  - Verified byte-for-byte that all 34 `PFlt` DPF DTC paths (`DFP 165..198`), `PFlt` `DSM_InhDfp`, `PFltCD` sensors, and `PFlt_swtPhysModOff_C` (`0x0F1216 = 0x01`) are already factory-off in `org.bin` (`0` bytes altered).
- **Smooth, Engine-Safe Stage 1+ & Crisp Driver Wish:**
  - Soft low-RPM ramp (`1000–1500 RPM`: `132 -> 245 Nm`) to protect `F9Q` conrod bearings and dual-mass flywheel; `375 Nm` plateau at `2000–2250 RPM`.
  - Smooth `AccPed` (`0x0C11F8`) throttle response across `1100–4300 RPM` with **100% stock** idle rows (`680–800 RPM`), `0%–2%` pedal columns, and brake–gas plausibility (`0x0C11F1 = 0x01`) — eliminating idle hunting and self-revving.
  - Gearbox torque (`0x0D7820..0x0D79D3`): Master & Gears 2–6 = `385 Nm`, Gear 1 = `365 Nm`, Reverse = `315 Nm`.
  - Inner torque cap (`0x0D40F0 = 440 Nm`), normal-temp cap (`0x0D4158`/`0x0D42A0 = 75 mg/str` with overheat protection preserved), `NM2IQ` (`0x0D628A` scaled linearly to `410 Nm`), cliff-free `1.10 Lambda` (`max drop <= 0.18`), `1.55 bar` (`2550 mbar`) boost tapering to `1.38 bar` @ `4250 RPM` (`SVBL = 2700 mbar`), stock `1600 bar` rail ceiling never exceeded, and progressive `+1.0°..+1.3°` SOI advance (`<= 22.0°`, `max jump <= 20`).
- **4300 RPM Popcorn Hardcut & Protected Stock Systems:**
  - Synchronized `4300 -> 4305 RPM` (`5 RPM` step) zero-torque fuel cut across Torque Limiters `0x0D3358`, `0x0D403C`, and Driver Wish `0x0C11F8`.
  - `P0100` (MAF), `P0235` (MAP), `P0500` (VSS), `P0830` (Clutch), `P0530` (A/C), `P242A/B` (Pre-turbo EGT), cranking, glow plugs, and `0x0FDEFC..0x0FDF7B` remain **100% stock `org.bin`**.

---

## Documentation & Dyno Reports

- **[TECHNICAL_REPORT.md](./TECHNICAL_REPORT.md)** — Full English technical documentation, byte-level address map, protected-region audit, and legacy defect analysis.
- **[Suzuki_Grand_Vitara_1.9_DDiS_Dyno_Curve_and_Report.pdf](./Suzuki_Grand_Vitara_1.9_DDiS_Dyno_Curve_and_Report.pdf)** — 2-page English Dyno & Calibration PDF report.
- **[GitHub Releases](https://github.com/AyemKaan/Suzuki-Grand-Vitara-1.9-DDiS-EDC16C3/releases)** — Direct download packages for all verified binaries and the 2-page PDF Dyno Report.

---

## Compatible Hardware, Software, Tools & Solved DTC Reference

- **Vehicle & Engine Codes:** Suzuki Grand Vitara JT 1.9 DDiS (2005–2015), Renault `F9Q`, `F9Q-B264`, `F9Q 264`, `1.9 dCi`, Garrett `GT1749V` VNT Turbo, Bosch `CP3` High-Pressure Fuel Pump.
- **Bosch & OEM ECU Numbers:** Bosch `EDC16C3`, `EDC16C3-10.25`, SW `1037382039`, `382039`, `1037382039P500_V50`, `V30_W84`, HW `8200638060`.
- **Disabled / Limp-Cleared DTC Paths (Final Recommended Binary):**
  - **Boost / N75 (`PCR` & `BPACD`):** `P0243`, `P0033`, `P0034` (FCL + `DSM_InhDfp` turbo/torque cuts cleared; `0x0CC9A4..A5` & `P0651` N75-cut bytes `0x1E`/`0x41` cleared).
  - **EGR (`EGRCD`):** `P0403`, `P0409` completed on top of `org.bin`'s already-disabled `P0486`, `P0487`, `P2141`, `P2142`, `P2413`.
  - **TVA:** `P0638` (`DFP 218..223` FCL + `0x0CCB92..0x0CCBB5` limp block).
  - **DPF (`PFlt`):** Already factory-disabled (`DFP 165..198`) in `org.bin`.
- **Compatible Flash Tools (`1,048,576` Bytes):** Alientech `Kess V2` (OBD), `K-TAG` (BDM), `MPPS`, `Galletto FGTech`, `PCMflash`, `WinOLS`.

---

> **Disclaimer:** These binaries are calibrated strictly for **Suzuki Grand Vitara 1.9 DDiS** vehicles matching **SW `1037382039P500_V50` / HW `8200638060`** (`Bosch EDC16C3-10.25`) and built directly on `org.bin`. Always keep a backup of your original ECU read before flashing. Use at your own risk; off-road / motorsport use where applicable.
