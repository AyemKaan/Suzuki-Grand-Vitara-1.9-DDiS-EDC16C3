# Suzuki Grand Vitara 1.9 DDiS (F9Q / Bosch EDC16C3-10.25) — Clean `org.bin` ECU Technical Report

This document provides the complete byte-verified technical specification, hex map addresses, root-cause fixes, protected stock regions, and legacy defect audit for the clean **`org.bin`-based** tuning package (**Stage 1+**, **4300 RPM Popcorn**, **EGR OFF**, **Factory-OFF DPF Verified**, **TVA `P0638` OFF**, and **±3000 mbar Air-Leak / N75 Shutoff Limp-Mode Fix**).

---

## 1. Vehicle, ECU & Checksum Identification

- **Vehicle / Engine:** Suzuki Grand Vitara 1.9 DDiS (`F9Q-B264`, 5-speed manual, 4x4)
- **Factory Output:** `129.2 HP` (`PS`) @ `3750 RPM` / `300.0 Nm` @ `2000 RPM`
- **ECU Hardware / Software:** Bosch `EDC16C3-10.25` — HW `8200638060` / SW `1037382039P500_V50` (`V30_W84`)
- **Base Read (`org.bin`):** `1,048,576 bytes` (`SHA256: 34617d656134b72d56241d06ee3624fc8ffc6533a61010c9d0383d08b5d3ab29`)
- **Checksum Region & Rule:**
  - `SumBE32(0x0C0000 .. 0x0FDF7F) == 0xD01FE500`
  - 32-bit Big-Endian checksum word resides at `0x0FDF7C .. 0x0FDF7F`

---

## 2. Active Verified Binary Inventory (Root Directory)

| File Name | Output / Limiter | Checksum (`0x0FDF7C`) | `SumBE32` | Diff vs `org.bin` | Description |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`Suzuki_Grand_Vitara_org_Stage1_PLUS_Popcorn_EGR_DPF_TVA_LimpFix_CLEAN.bin`** | **~168 HP / 375 Nm**<br>**4300 RPM Popcorn** | **`0x1C584B15`** | `0xD01FE500` | `3,225 B` | **FINAL RECOMMENDED** — `org.bin` base, Stage 1+ + Popcorn, EGR/DPF/TVA (`P0638`) OFF, `±3000 mbar` air-leak/N75 fix, crisp smooth Driver Wish, 1st `365 Nm` / Rev `315 Nm` / 2–6th `385 Nm`. |
| **`Suzuki_Grand_Vitara_org_Stage1_PLUS_Popcorn_EGR_DPF_LimpFix_CLEAN.bin`** | ~168 HP / 375 Nm<br>4300 RPM Popcorn | `0x7BA5C98B` | `0xD01FE500` | `3,086 B` | Clean `org.bin` base, EGR/DPF OFF, `±2000 mbar` air-leak/N75 fix, TVA active, 1st `340 Nm` / Rev `275 Nm`. |
| **`org.bin`** | 129.2 HP / 300 Nm<br>4800 RPM Stock | `0xB32F5EFA` | `0xD01FE500` | `0 B` | Vehicle's original OBD read (factory DPF-off + partial EGR-off). |
| **`original_suzuki_fabrika.bin`** | 129.2 HP / 300 Nm<br>4800 RPM Stock | `0xA6A826E2` | `0xD01FE500` | `243 B` | Untouched factory reference binary (factory DPF-off calibration). |

*(All 6 older `original_suzuki_fabrika.bin`-based binaries have been removed from this repository; see Section 7 for the full defect audit.)*

---

## 3. Air-Leak / N75 / VNT Limp-Mode Root Cause & Fix

### 3.1. Why Manifold / Intake Leaks Triggered N75 Shutoff
When a minor manifold or intake leak prevents actual boost (`MAP`) from tracking desired boost within the narrow stock deviation limits (`PCR_pDvtMax = +400 mbar`, `PCR_pDvtMin = -200 mbar`), the ECU raises `P0243` (`DFP 163/164`) and executes `DSM_InhDfp` inhibition byte `0x1E` (along with `0x1F`, `0x21`, `0x22`, `0x9B`/`0x9C`), disabling N75 turbo vacuum control and forcing limp mode.

### 3.2. Applied Clean Fix (`TVA_LimpFix_CLEAN.bin`)
- **`PCR_pDvtMax_C` (`0x0F043A`, `s16`):** Widened `400 -> +3000 mbar` (`2000` in `LimpFix_CLEAN`).
- **`PCR_pDvtMin_C` (`0x0F043C`, `s16`):** Widened `-200 -> -3000 mbar` (`-2000` in `LimpFix_CLEAN`).
- **`P0243` (`DFP 163` & `164`):** Zeroed FCL bytes `0x0CB67C` (`0x0D -> 0x00`) and `0x0CB681` (`0x0D -> 0x00`), plus `DSM_InhDfp` blocks `0x0CC9C2..0x0CC9CC` (`11 B`) and `0x0CC9D2..0x0CC9D8` (`7 B`).
- **`P0033 / P0034` (`BPACD` N75 Solenoid, `DFP 25, 26, 27`):** Zeroed FCL bytes `0x0CB454` (`0x0D -> 0x00`), `0x0CB459` (`0x10 -> 0x00`), `0x0CB45E..0x0CB45F` (`0x0D 0x0D -> 0x00 0x00`), plus `DSM_InhDfp` blocks `0x0CC6BC..0x0CC6C1` (`6 B`), `0x0CC6CA..0x0CC6D0` (`7 B`), and `0x0CC6DB..0x0CC6E0` (`6 B`).
- **Additional N75-Cut Links Cleared (`TVA_LimpFix_CLEAN` only):**
  - `0x0CC9A4..0x0CC9A5` (`9B 1E`): set to `0x00 0x00`.
  - `P0651` `DSM_InhDfp` (`0x0CCB51..0x0CCB66`, `22 B`): removed **ONLY** `0x1E` and `0x41` by left-shifting the remaining 20 safety FIDs and padding `0x00 0x00` at the end (`0x0CCB65..0x0CCB66`) — zero mid-list nulls.
- **VNT Base Control & Overboost Bleed Preserved 100% Stock:**
  - All 5 main VNT base maps (`0x0EA334`, `0x0EA578`, `0x0EA7BC`, `0x0EAA14`, `0x0EB33E`), closed-loop PID (`0x0EF7CA..0x0EFAD3`), `PCR_rMin_CUR` / `PCR_rMin_C` / `PCR_rDflVal` (`410` = `5%`), `PCR_qGvnrOff_CUR` (`0x0F0672 = 300`), `PCR_qGvnrOn_CUR` (`0x0F06C6 = 350`), `PCR_rGvnrMax*` (`0x0EFDD6`, `0x0EFECA`, `0x0F00CA`), and startup timers (`0x0F0788..0x0F078D = 150, 100, 700`) remain **100% identical to `org.bin`**.

---

## 4. Complete EGR, TVA (`P0638`) & Factory-OFF DPF Breakdown

| System | Status in `org.bin` | Applied in `TVA_LimpFix_CLEAN.bin` | Exact Hex Addresses |
| :--- | :--- | :--- | :--- |
| **EGR Hysteresis 1 & 2** | Already zeroed | Preserved (`0`) | `0x0C7084..0x0C709F`, `0x0C70BE..0x0C70D9` |
| **EGR Hysteresis 3** | Active (`1850..400`) | **Zeroed (`0`)** | `0x0C7008..0x0C7023` (RPM axis `0x0C6FEC..0x0C7007` preserved) |
| **EGR `DSM_InhDfp` & Prior DTCs** | Already zeroed | Preserved (`0`) | `0x0CC786..0x0CC80B`; `DFP 57,58,60,61,63,67` (`P0486, P0487, P2141, P2142, P2413, P0403, P0409`) |
| **Remaining EGR DTCs** | Active (`0x08/0x09`) | **Zeroed (`0`)** | `DFP 68` `0x0CB503` (`P0403`), `DFP 69` `0x0CB504` (`P0409`), `DFP 70` `0x0CB509` (`P0409`) |
| **EGR Open-Loop & Aux Maps** | Stock (`6717/6963/1750`) | **Kept 100% stock** | `0x0C69B2`, `0x0C6BF6`, `0x0C6EE4` (`0x0C6F18..0x0C6F77`) |
| **TVA (`P0638`) Fault Classes** | Active (`03/06/12/13`) | **Zeroed (`0`)** | `DFP 218..223` (`0x0CB758`, `0x0CB75D`, `0x0CB762..0x0CB763`, `0x0CB764`, `0x0CB768`, `0x0CB76C`) |
| **TVA (`P0638`) Limp Block** | Active (`36 B`) | **Zeroed (`0`)** | `0x0CCB92..0x0CCBB5` (includes `0x1E` & `0x9B` N75-cut bytes) |
| **DPF (`PFlt`) System** | **Factory-OFF** | **Kept 100% `org.bin`** | `DFP 165..198` (`0x0CB684..0x0CB70B` = `0`), `PFlt` `DSM_InhDfp` (`0x0CC9D9..0x0CCACC`), `PFltCD` (`0x0F32F6..0x0F351E`), `PFlt_swtPhysModOff_C` (`0x0F1216 = 0x01`) |

---

## 5. Stage 1+ & 4300 RPM Popcorn Calibration

### 5.1. Driver Wish (`AccPed_trqEng_MAP` — `0x0C11F8`, `11x10`)
- `0x0C11F1` (`AccPed_swtPlausCheckReqd_C`): kept stock (`0x01`).
- Idle rows (`680, 700, 800 RPM`) and pedal columns `0%` (`col 0`) and `2%` (`col 1`): kept **100% stock `org.bin`**.
- Rows `3..9` (`1100..4300 RPM`, `7.5%–100%` pedal): tuned smoothly and proportionally in `TVA_LimpFix_CLEAN.bin` for crisp throttle response without low-RPM jerk (`row 3` `7.5%` kept stock `701`).
- Row `9` Y-axis changed `4500 -> 4300 RPM`; Row `10` (`4800 -> 4305 RPM`) zeroed (`0`) for synchronized Popcorn cut.

### 5.2. Main Torque Limiters (`0x0D3358`, `25x1` & `0x0D403C`, `18x1`)
Synced identically across both limiters (`HP (PS) = Nm × RPM / 7023.5`):

| Engine Speed (RPM) | Stock Torque / Power | **Stage 1+ Clean Popcorn** |
| :---: | :---: | :---: |
| **1000** | `132.0 Nm` / `18.8 HP` | **`132.0 Nm` / `18.8 HP`** *(stock)* |
| **1250** | `160.0 Nm` / `28.5 HP` | **`165.0 Nm` / `29.4 HP`** |
| **1500** | `222.0 Nm` / `47.4 HP` | **`245.0 Nm` / `52.3 HP`** |
| **1750** | `275.0 Nm` / `68.5 HP` | **`320.0 Nm` / `79.7 HP`** |
| **2000** | **`300.0 Nm`** / `85.4 HP` | **`375.0 Nm` / `106.8 HP`** |
| **2250** | `299.0 Nm` / `95.8 HP` | **`375.0 Nm` / `120.1 HP`** |
| **2500** | `297.0 Nm` / `105.7 HP` | **`372.0 Nm` / `132.4 HP`** |
| **2750** | `294.0 Nm` / `115.1 HP` | **`366.0 Nm` / `143.3 HP`** |
| **3000** | `283.0 Nm` / `120.9 HP` | **`355.0 Nm` / `151.6 HP`** |
| **3250** | `270.0 Nm` / `124.9 HP` | **`342.0 Nm` / `158.3 HP`** |
| **3500** | `255.0 Nm` / `127.1 HP` | **`326.0 Nm` / `162.5 HP`** |
| **3750** | `242.0 Nm` / **`129.2 HP`** | **`308.0 Nm` / `164.4 HP`** |
| **4000** | `220.0 Nm` / `125.3 HP` | **`285.0 Nm` / `162.3 HP`** |
| **4300** | `196.0 Nm` / `120.0 HP` | **`285.0 Nm` / `174.5 HP`** *(limiter ceiling)* |
| **4305** | `195.6 Nm` / `119.9 HP` | **`0.0 Nm` / `0.0 HP` (Popcorn Hardcut)** |

### 5.3. Gearbox, Inner Torque, `NM2IQ` & Protection Caps
- **Gearbox Limits (`0x0D7820..0x0D79D3`):** `Gearbx_trqInMax_C` (`0x0D7820`) = `385 Nm`; Gears 2–6 (`0x0D7860`, `0x0D789E`, `0x0D78DC`, `0x0D791A`, `0x0D7958`) = `385 Nm`; Gear 1 (`0x0D7822`) = **`365 Nm`** (`340 Nm` in `LimpFix_CLEAN`); Reverse (`0x0D7996`) = **`315 Nm`** (`275 Nm` in `LimpFix_CLEAN`).
- **Inner Torque Limiter (`EngPrt_trqNLim_CUR`, `0x0D40F0`, `25x1`):** Raised `400 -> 440 Nm` (`40–4500 RPM`) so outer `375 Nm` + friction (`EngM_trqFrc_MAP` `0x0D3710`) is unclipped.
- **Overheat Quantity Caps (`0x0D4158` `8x8`, `0x0D42A0` `6x6`):** Normal-temperature ceiling raised `70.0 -> 75.0 mg/str` while preserving `+80°C` fuel and `+119..130°C` coolant overheat derating.
- **`FMTC_trq2qBas_MAP` (`NM2IQ`, `0x0D628A`, `16x16`):** Last 4 X-axis breakpoints extended `[3200, 3400, 3600, 3800] -> [3250, 3500, 3800, 4100]` (`cols 0..11` kept stock, strictly monotonic across every row up to `73.6 mg/str`).
- **Duration Maps (`0x0E7C8A`, `0x0E7F56`, `16x20`):** Untouched (`100%` stock — already calibrated up to `85 mg/str`).

### 5.4. Smooth Smoke Limiters (5x Lambda), Boost, Rail & SOI
- **5x Lambda Maps (`0x0D5688`, `0x0D58CC`, `0x0D5B10`, `0x0D5D54`, `0x0D5F98`):** Rows `< 1500 RPM` and columns `< 525 mg/str` kept 100% stock. Above `525 mg/str`, smoothly tapered `1220 -> 1180 -> 1140 -> 1100` (`1.10 Lambda` = `15.95:1 AFR`) with adjacent-column drop capped at **`<= 180` (`0.18 Lambda`)** across all 5 maps.
- **6x Boost Target Maps (`0x0EC986`, `0x0ECBCA`, `0x0ECE0E`, `0x0ED066`, `0x0ED732`, `0x0ED98A`):** Peak `2550 mbar` (`1.55 bar`) at `2500–3250 RPM`, tapering to `2480 -> 2440 -> 2380 mbar` at `3750–4250 RPM` (preserving any higher stock cell such as `2400`/`2350`). `< 1750 RPM`, `> 4250 RPM`, and `< 40 mg/str` IQ kept 100% stock.
- **Boost Limiters & SVBL:** `SVBL` (`0x0EC938`) = `2700 mbar`; `0x0EC6E0`/`0x0EC7A8` = `2680 mbar`; `0x0ED2AA` (`16x16`) and atmospheric limiters `0x0EC326`/`0x0EC41A`/`0x0EC522` (`>= 900 hPa`, including `980 hPa`) raised to `target + 100 mbar` (`<= 850 hPa` high-altitude protection kept 100% stock).
- **4x Rail Maps (`0x0F4128`, `0x0F4390`, `0x0F472E`, `0x0F4972`):** `+10 / +20 / +30 bar` smoothing for `>= 1750 RPM` and `>= 30 mg/str` IQ; strictly capped at **`16000` (`1600 bar`)** factory limit (`0x0F4C7E` limiter kept stock).
- **9x SOI Maps (`0x0D9534..0x0DCC10`):** Progressive `+10..+55` units (`<= +1.29°`) for `>= 2000 RPM` and `>= 40 mg/str` IQ (`max <= 939` = `22.0°`, max step jump `<= 20` units; SOI limiters `0x0DA2CC`, `0x0DC74C`, `0x0DC880` kept stock).

---

## 6. Protected 100% Stock Systems (`0 Bytes` Diff vs `org.bin`)

All of the following were byte-verified as **100% identical to `org.bin`**:
- `P0100` (MAF), `P0235` (MAP), `P0500` (`VSSCD` `0x0CB780..0x0CB787` & `0x0CCBCF..0x0CCBFA`), `P0830` (`ConvCD` `0x0CA490..0x0CA4A7`), `ACCD` (`0x0CC5EC..0x0CC5F9`), `P242A/P242B` (Pre-turbo EGT), `0x0C11F1 = 0x01` (Brake–Accelerator plausibility), idle RPM, cranking (`StSys`), glow plugs (`GlwCD`/`GlwCtl`), all 5 main VNT maps/PID/`PCR_rMin`/`PCR_qGvnrOff/On`/`PCR_rGvnrMax*`/`PCR_rDflVal`/`PCR_tiDeb`, `0x0C69B2`/`0x0C6BF6`/`0x0C6EE4`, `PFlt` (DPF), and `org.bin`'s tail block `0x0FDEFC..0x0FDF7B`.

---

## 7. Legacy Package Audit (Removed Legacy Binaries)

All 6 removed legacy tuned files shared these 10 defects (eliminated in the clean `org.bin` rebuild):
1. Built on `original_suzuki_fabrika.bin` instead of `org.bin` (`126` bytes mismatched in `0x0FDEFC..0x0FDF7B`).
2. `0x0C11F1` set to `0` (Brake–Gas plausibility disabled).
3. Aggressive low-pedal Driver Wish inflation (`2500 RPM @ 7.5%` = `480–520` vs stock `390`).
4. Corrupted `ACCD` A/C `DSM_InhDfp` list (`0x0CC5EC..0x0CC5EE` zeroed mid-list).
5. Unrelated `P0500` (VSS) and entire `P0651` `DSM_InhDfp` wiped out.
6. `1,120` bytes of unrelated EGR/AirCtl maps modified (`0x0C69B2`/`0x0C6BF6 -> 8192` and `0x0C6F18..77 -> 0`).
7. `PCR_qGvnrOff/On` lowered (`300/350 -> 150/200` or `100/150`), causing VNT PID oscillation near idle/overrun.
8. `3` `PCR_rGvnrMax*` maps modified (`215` bytes).
9. Boost deviation threshold too narrow (`±650 mbar`) for an intake/manifold leak.
10. Sharp `Lambda 4` (`576`-unit drop) and `SOI` (`+65`-unit step) transition cliffs; plus `ConvCD` clutch hack in `DebriyajSensorsuz` variants and `0–5 km/h` speed-based `2750 RPM` Launch Control trap in `LaunchControl`.
