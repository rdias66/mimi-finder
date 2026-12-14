# DIY tracker hardware: options, cost in Brazil, battery budget

Research for issue #4 (map: #1). Researched 2026-12-14. Prices are in BRL, converted at the
BCB PTAX sell rate of **R$ 5,7686 / US$ on 2026-12-14** [S20]. **[unverified]** marks a figure that
no primary source states: an estimate, a secondary report or an assumption. Check those before buying.

## Bottom line

- **Use LTE Cat-1, not Cat-M/NB-IoT.** Cat-1 boards (A7670SA, SIM7670G) work on an ordinary 4G
  prepaid SIM and can keep the cellular link up while GNSS runs. The SIM7080G (Cat-M/NB-IoT) cannot
  run GNSS and cellular at the same time [S2][S3]. It also needs a SIM with Cat-M/NB-IoT enabled,
  and I found no current evidence that Brazilian prepaid plans offer that [S23].
- **Power budget:** about **26-54 mA while away** (one fix and report a minute) and about **1 mA at
  home** (modem off, deep sleep). A **1200 mAh LiPo (23 g)** covers 2-3 days with margin. A
  **2000 mAh LiPo (34 g)** covers 5-7 days. Either keeps the device near 100 g, under 1 % of
  Mimi's 15 kg.
- **R$300 buys one board, not two.** One all-in-one LilyGO Cat-1 board costs about R$230-260
  delivered. Add a battery, accelerometer and printed case and the "spare" can only be a second
  battery and antenna. A second board pushes the total to about R$500.
- **Top pick: LilyGO T-A7670SA R2 with GPS (SKU Q335).** Runner-up: **LilyGO T-SIM7670G-S3 (H707)**.
  Both need no soldering for the core function.

## Criteria (from map #1)

1. **Small and secure on the dog:** size and weight of the board plus battery, whether a flat LiPo
   fits, and the enclosure.
2. **A report every minute while away:** cellular that works in Brazil with a common prepaid SIM,
   GNSS and cellular able to run together, and band support.
3. **Battery:** sleep currents and whether 2-3 days (acceptable) or 5-7 days is reachable.
4. **Cost:** about R$300 delivered including a spare, with Remessa Conforme taxes.
5. **Little soldering:** a dev board with a ready case is preferred.
6. **Brazil specifics:** Anatel, 2G/3G sunset, import rules.

## Options compared

| Option | Cellular | GNSS | Battery hookup | Sleep figures | Price (US$, vendor) | Soldering | Verdict |
|---|---|---|---|---|---|---|---|
| **LilyGO T-A7670SA R2 + GPS (Q335)**, ESP32-WROVER | LTE Cat-1 FDD B1/2/3/4/5/7/8/28/66, GSM 850/900/1800/1900 [S4] | Built into the modem (A7670SA-FASE) [S4] | 18650 holder on board (cell not included); a PH2.0 power cable is in the box [S6] | Modem in LTE sleep (DRX 0.32 s): 2 mA; idle: 23 mA; power-off: 20 µA [S7]. Modem sleep needs battery power, because USB on VBUS blocks it [S9] | 32.89 (sold out at LilyGO on 2026-12-14) [S6] | None. Snap-on antennas; headers only if an accelerometer is added | **Top pick** |
| **LilyGO T-SIM7670G-S3 (H707)**, ESP32-S3 | LTE Cat-1 FDD B1/2/3/4/5/7/8/18/19/20/26/28/66, TDD B38-41; no GSM [S5] | Built in; antenna power is switched by modem GPIO4 [S10] | The wiki lists a "3.7 V Li-Po battery connector with charging" [S5]. The repo doc also mentions an 18650 holder [S10] **[unverified which]** | Not published ("TBD") [S5][S8] | 36.02 (sold out on 2026-12-14) [S5b] | None | Runner-up |
| LilyGO T-A7670SA-S3 Standard (H801) | Same modem as Q335 [S11] | Built in [S11] | 18650 holder plus VBAT pin; Qwiic port; seamless USB/battery switching [S8][S11] | "TBD" [S8] | Unknown (Tindie listing only) | None. An accelerometer plugs into Qwiic | Check its price; could replace Q335 |
| LilyGO T-SIM7080G-S3 / -PMU (H606) | Cat-M / NB-IoT only, no 2G/3G/4G [S2] | Built in, but **mutually exclusive with cellular** [S2][S3] | Flat-top 18650, AXP2101 PMU, solar [S2][S8] | Board deep sleep about 360 µA; timed GNSS upload about 1.2 mA (LilyGO examples) [S2]. Modem PSM 3.2 µA, sleep 0.6 mA, idle 10 mA [S1] | 36.41 [S12] | None | Reject: every report must stop the network to get a fix, and Cat-M on a prepaid SIM is unproven [S23] |
| Seeed XIAO ESP32S3 + L76K GNSS + separate Cat-1 module | Needs a separate A7670/SIM7670 breakout **[price unverified]** | L76K: 29 mA tracking, 20 µA standby, 8 µA backup, hot start 2 s [S13] | Battery pads on XIAO; charging 50 mA fast [S14] | XIAO deep sleep 14 µA [S14] | 7.49 + 10.90 + modem [S14][S15] | **Yes.** Wiring the modem supply (bursts up to 540 mA at max power [S7]), UART and battery | Smallest possible, but most work and highest risk |
| Seeed SenseCAP T1000-E (LoRa, Meshtastic) | **None.** LoRa 863-928 MHz plus BLE [S16] | AG3335 [S16] | Built in, 700 mAh [S16] | "Up to 2 days" (vendor FAQ) [S16] | 39.90 [S16] | None (finished IP65 product, 85×55×6.5 mm, 32 g) [S16] | Not a standalone answer: it needs LoRa gateways or mesh nodes along her routes. Only fits a hybrid |
| Nordic Thingy:91 X (nRF9151) | LTE-M / NB-IoT [S17] | Built in [S17] | 1350 mAh LiPo built in [S17] | Not checked | About NZ$ 181 ex-GST (element14) [S17] | None | Over budget, and has the same Cat-M SIM problem |
| nRF52 boards (e.g. RAK4631) | None (BLE/LoRa only) | Add-on | - | - | - | - | No cellular, so they fail criterion 2 |

Band check: Brazilian operators run LTE IoT on 700 MHz (B28) and 1800 MHz (B3) [S23]. Both Cat-1
picks cover B28 and B3, plus B7 and B1. The LilyGO board selector marks the A7670SA as the "SA
regional variant for South America" [S8]. A secondary listing (manuals.plus) claims the A7670SA
module carries **Anatel certification [unverified]**; I found no Anatel SCH record. Nothing says the
SIM7670G or the finished LilyGO boards are homologated.

## Power budget

### Source figures

| Part | State | Current | Source |
|---|---|---|---|
| A7670 modem (VBAT 3.8 V) | LTE sleep, DRX 0.32 s | 2 mA typ. | [S7] table 40 |
| | LTE idle (awake, not sending) | 23 mA typ. | [S7] |
| | Sending at 23 dBm | B28 340 mA, B3 540 mA, B7 not listed | [S7] |
| | Powered off | 20 µA | [S7] |
| GNSS (L76K used as a proxy for the modem's built-in GNSS) | Acquisition / tracking | 29 mA | [S13] |
| | Standby / backup | 20 µA / 8 µA | [S13] |
| | Hot start | 2 s | [S13] |
| u-blox MAX-M10S (low-power alternative) | Tracking, 2 GNSS at 3 V | 24 mW, about 8 mA | [S18] |
| ESP32-S3 | Deep sleep / light sleep | 7 µA / 240 µA (chip only) | [S19] |
| Whole LilyGO T-SIM7080G board | Deep-sleep example | about 360 µA | [S2] |
| LIS3DH accelerometer | Low-power | down to 2 µA | [S21] |

### Assumptions (all [unverified])

- The modem's built-in GNSS draws about the same as the L76K (29 mA), plus **5 mA for the active
  antenna's LNA**.
- **Each report:** 3 s of connected-mode sending at an average 250 mA (below the 340-540 mA peak,
  since a small packet rarely runs at full power), then a 10 s RRC tail at 23 mA. The modem then
  returns to LTE sleep. The per-minute average is (3×250 + 10×23)/60 = **16.3 mA**.
- **MCU and board overhead while away:** 2 mA (light sleep, regulators, about 1 s awake a minute).
- **At home:** the modem is powered off, GNSS is in backup and the ESP32 is in deep sleep (board
  about 0.36 mA). The accelerometer wakes it (0.01 mA). A Wi-Fi presence check every 5 minutes costs
  2 s at 100 mA, an average of 0.67 mA. Total **about 1.06 mA**.
- **Typical day:** 3 h away (walks) and 21 h at home.
- **Usable capacity:** 80 % of the rated mAh, for cutoff, ageing and heat.

### Per-mode averages

| Mode | GNSS | Modem | Reports | MCU and board | **Average** |
|---|---|---|---|---|---|
| A. Away, GNSS always on | 34 | 2 | 16.3 | 2 | **54.3 mA** |
| B. Away, GNSS on for 10 s each minute (hot start) | 34 × 10/60 = 5.7 | 2 | 16.3 | 2 | **26.0 mA** |
| H. At home, modem off | - | 0.02 | - | 0.36 + 0.67 + 0.01 | **1.06 mA** |
| H2. At home, modem registered and asleep | - | 2 | - | 1.04 | **3.06 mA** |

Mode B depends on hot starts staying around 2 s. Between buildings fixes can take longer, so
mode A is the safe planning case. A MAX-M10S (about 8 mA) instead of the modem's built-in GNSS
would cut mode A to about 28 mA, but it means adding an external module.

### Battery needed

Daily use: (3 h × away) + (21 h × home).

| Scenario | mAh/day | 2 days | 3 days | 5 days | 7 days |
|---|---|---|---|---|---|
| A + H (GNSS always on, modem off at home) | 185 | 463 | 695 | 1158 | 1622 |
| B + H (GNSS duty-cycled) | 100 | 251 | 376 | 627 | 878 |
| A + H2 (modem kept up at home) | 227 | 568 | 853 | 1421 | 1989 |

Each "N days" column is the rated capacity needed: mAh/day × N / 0.8.

An escape is all "away". At mode A a 1200 mAh cell gives **about 18 h** of continuous reports
every minute, a 2000 mAh cell **about 29 h** and a 2500 mAh cell **about 37 h**. Mode B roughly
doubles each.

### Candidate cells (Adafruit figures as a size reference; local cells of the same format are similar)

| Cell | Size | Weight | Covers | Source |
|---|---|---|---|---|
| LiPo 1200 mAh | 34 × 62 × 5 mm | 23 g | 2-3 days in every scenario (4.2-5.2 days in A) | [S22a] |
| LiPo 2000 mAh | 60 × 36 × 7 mm | 34 g | 5-7 days (7.0-8.6 days in A) | [S22b] |
| LiPo 2500 mAh | 50 × 60 × 7.3 mm | 50 g | 7+ days with margin | [S22c] |
| 18650, 2200 mAh | Ø18 × 69 mm | 46 g | Same as 2000 mAh, but round and bulky | [S22d] |

**Against a 15 kg dog:** Tractive's DOG 6 weighs 39 g (71 × 29 × 17 mm) and is sold for dogs of
4 kg and up [S24], about 1 % of the smallest dog it is meant for. The estimated device here (board
plus antennas about 30 g **[unverified]**, 2000 mAh LiPo 34 g, printed case 25-40 g **[unverified]**)
comes to **about 90-105 g, 0.6-0.7 % of 15 kg**. The weight is acceptable; size and how securely it
mounts matter more. A flat LiPo packs much better against a collar or harness than the board's 18650
holder. Use the flat cell and leave the holder empty.

## Cost delivered in Brazil

### Import tax as of 2026-12-14

- **Federal import tax (II) is 0 % on purchases up to US$50** made by individuals on platforms
  certified under Remessa Conforme. The rate has been in force since May 2026 (MP 1.357/2026) and
  was made law by **Lei 15.502/2026** (published 2026-09-10) [S25][S26].
- **Above US$50:** Receita applies an automatic US$30 deduction [S26]. The law allows the rate on the
  US$50-3,000 band to be cut to 30 % (previously 60 %) [S25]. **[unverified]** whether the 30 % rate
  is in force yet.
- **State ICMS still applies: 17 % in most states, up to 20 %** [S26]. The Remessa Conforme ICMS is
  charged "por dentro", which makes the effective markup 20.5 % at 17 % ICMS and 25 % at 20 %
  **[unverified: I did not read the Convênio itself]**.
- **Practical rule:** keep each AliExpress order under US$50, product plus freight. One board per
  order is fine. LilyGO's own store ships by DHL/FedEx, and the buyer clears customs [S5b], so it
  falls outside Remessa Conforme. Buy LilyGO through its AliExpress store instead.
- **Anatel:** a telecom product an individual imports for their own use may need a self-declared
  conformity (Declaração de Conformidade) or homologation, or it can be held at customs. Reports
  differ on whether the R$200 fee still applies [S27] **[unverified]**.

### Price estimates (vendor US$ × PTAX ÷ (1 − ICMS); II 0 %; freight not included)

| Item | US$ (vendor) | R$ before tax | R$ at 17 % ICMS | R$ at 20 % ICMS |
|---|---|---|---|---|
| LilyGO T-A7670SA R2 + GPS | 32.89 [S6] | 189.73 | **228.59** | 237.16 |
| LilyGO T-SIM7670G-S3 | 36.02 [S5b] | 207.78 | **250.34** | 259.73 |
| LilyGO T-SIM7080G-S3 | 36.41 [S12] | 210.03 | 253.05 | 262.54 |
| XIAO ESP32S3 + L76K (no modem) | 18.39 [S14][S15] | 106.08 | 127.81 | 132.61 |
| SenseCAP T1000-E | 39.90 [S16] | 230.17 | 277.31 | 287.71 |
| LIS3DH breakout (Adafruit, STEMMA QT/Qwiic, 1.5 g) | 4.95 [S21] | 28.55 | 34.40 | 35.69 |

- **AliExpress prices in BRL could not be read.** The listings render client-side, and I found no
  BRL listing for these boards. LilyGO's AliExpress price, freight and its own exchange rate can
  differ from the figures above **[unverified]**.
- **Mercado Livre** blocks automated reads. Search snippets show LilyGO cellular boards sold in
  Brazil at **R$350 (T-Call A7670E) and R$450 (T-SIM7000G)**, undated **[unverified]**. Mercado Livre
  costs about 1.5-2× AliExpress for these boards, though delivery is faster.
- A 1200-2000 mAh LiPo with a JST-PH lead, a generic LIS3DH and a service-printed case are cheap
  local items. **I found no source for their prices: check Mercado Livre.** As a guess, about R$30-60
  for the LiPo and R$30-60 for printing **[unverified]**.

### Fitting the ~R$300 budget (T-A7670SA, 17 % ICMS)

| Item | R$ |
|---|---|
| T-A7670SA R2 + GPS | 229 |
| LIS3DH (generic AliExpress, or the Adafruit one at about R$34) | about 15-34 [unverified] |
| 1200 or 2000 mAh LiPo (Mercado Livre) | about 30-60 [unverified] |
| Printed case | about 30-60 [unverified] |
| **Total** | **about 305-385** |

The budget covers one tracker with a **spare battery and antenna**, not a spare board, and runs
slightly over. To bring it down, use the board's own 18650 holder with a cell you already own for
prototyping (no LiPo purchase), or print the case yourself. A second board raises the total by about
R$230.

### Delivery times

- LilyGO's own store: DHL/FedEx 7-10 business days; Standard Express 10-25 business days; overseas
  warehouse 7-15 [S5b].
- AliExpress to Brazil and Mercado Livre: no primary source. AliExpress is typically 2-4 weeks and
  Mercado Livre a few days **[unverified]**.

## Soldering per option

- **LilyGO all-in-one (Q335, H707, H801):** none for the core function. Antennas snap onto u.FL/IPEX
  connectors, the battery plugs into the 18650 holder or a PH2.0 lead [S6], and charging is over
  USB-C (500 mA) [S10][S11].
  - Accelerometer on Q335: solder the header pins, or use the I2C pins 21/22 [S4].
  - Accelerometer on H801: plug it into the Qwiic port [S8], no soldering.
  - Charge on battery, not with USB attached during sleep tests. On the A7670 boards USB on VBUS
    stops the modem sleeping [S9].
- **XIAO + L76K + modem:** real soldering and wiring: headers, a modem power path rated for 2 A
  bursts, a UART and an SIM holder.
- **T1000-E / Thingy:91 X:** finished devices, no soldering.

## Recommendation

**Build on the LilyGO T-A7670SA R2 with GPS (Q335), with a 1200 mAh flat LiPo for prototyping and a
2000 mAh LiPo for daily use, plus a LIS3DH for wake-on-motion.**

Why it wins on the criteria:

- **Every-minute reports:** Cat-1 keeps the cellular link up while GNSS runs. It works on any
  Brazilian 4G prepaid SIM. Its SA bands cover B28/B3/B7/B1.
- **Battery:** documented sleep figures (2 mA LTE sleep, 20 µA off) make the budget above credible.
  2-3 days is easy and 5-7 days is reachable with 2000 mAh.
- **Cost:** it is the cheapest all-in-one board.
- **Brazil:** it is the regional SA variant, and its module is the only candidate with a claimed
  Anatel certification.

**What would flip it to the T-SIM7670G-S3 (H707):**

- The Q335's GPS variant is unavailable (LilyGO's store shows it sold out and says the GPS version
  is ordered through customer service [S6]).
- The H707 turns out to be physically smaller, or to take a LiPo directly without an 18650 holder.
  Check its dimension drawing.
- You want the ESP32-S3 (native USB, lower sleep current).

If the S3-Standard **H801** is priced close to the Q335, prefer it: same modem, a Qwiic port for the
accelerometer, and seamless switching between USB and battery.

**Rejected:**

- **SIM7080G boards:** GNSS and cellular are mutually exclusive, and Cat-M availability on prepaid
  SIMs is uncertain.
- **XIAO DIY:** too much hardware work for a modest size gain.
- **LoRa (T1000-E, T-Beam):** there is no network on her routes. Revisit only for a hybrid.
- **Nordic boards:** over budget, or no cellular.

## Open questions for later tickets

1. Board dimensions and weight of Q335, H707 and H801: dimension drawings and a scale, once samples
   arrive.
2. Real sleep and report current on the chosen board, measured with USB disconnected.
3. Whether the built-in A7670SA GNSS gets hot starts fast enough for mode B. If not, add an L76K or
   MAX-M10S and duty-cycle it.
4. Prepaid SIM and coverage along her routes (coverage ticket). Cat-1 needs only ordinary 4G.
5. Current AliExpress BRL prices and the user's state ICMS rate, checked at purchase.
6. The Anatel import path for one unit for personal use.

## Sources

- [S1] SIMCom SIM7080G product page (power, bands, size): https://www.simcom.com/product/SIM7080G.html
- [S2] LilyGO T-SIM7080G repository README (GNSS/cellular exclusive, sleep about 360 µA, GNSS upload about 1.2 mA, PMU, solar): https://github.com/Xinyuan-LilyGO/LilyGo-T-SIM7080G
- [S3] LilyGO T-SIM7080G-S3 Standard doc (mutual exclusion): https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/blob/main/docs/en/esp32s3/sim7080-s3-standard/README.MD
- [S4] LilyGO A7670X ESP32 doc (SKUs, bands, built-in GPS, pins): https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/blob/main/docs/en/esp32/a7670-esp32/README.MD
- [S5] LilyGO T-SIM7670G-S3 wiki (bands, LiPo connector, protector): https://wiki.lilygo.cc/products/t-sim-series/t-sim7670g-s3/
- [S5b] LilyGO store, T-SIM7670G-S3 (US$36.02, shipping options, customs): https://lilygo.cc/products/t-sim-7670g-s3
- [S6] LilyGO store, T-A7670E/G/SA R2 (US$32.89, variants Q335/Q196, box contents, 18650 not included): https://lilygo.cc/products/t-sim-a7670e
- [S7] SIMCom A7670 series hardware design manual V1.06 (Chinese), table 40 current consumption, VBAT power-off current: https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/tree/main/datasheet/A76XX
- [S8] LilyGO board selector data (SKUs, battery, Qwiic, sleep "TBD"): https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/blob/main/docs/board-selector/app.js
- [S9] LilyGO ModemSleep example README (USB VBUS blocks modem sleep): https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/blob/main/examples/ModemSleep/README.MD
- [S10] LilyGO T-SIM7670G-S3 doc (charging 500 mA, battery type, GNSS antenna power): https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/blob/main/docs/en/esp32s3/sim7670g-s3/README.MD
- [S11] LilyGO T-A7670X-S3 Standard doc (H801 A7670SA-FASE): https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/blob/main/docs/en/esp32s3/a7670x-s3-standard/README.MD
- [S12] LilyGO store, T-SIM7080G-S3 (US$36.41): https://lilygo.cc/en-pl/products/t-sim7080-s3
- [S13] Quectel L76K Hardware Design V1.0 (29 mA, 20 µA standby, 8 µA backup, TTFF): https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/tree/main/datasheet/GPS
- [S14] Seeed XIAO ESP32S3 product page (US$7.49, 21 × 17.8 mm, 14 µA deep sleep, 50 mA charge): https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html
- [S15] Seeed L76K GNSS module for XIAO (US$10.90): https://www.seeedstudio.com/L76K-GNSS-Module-for-Seeed-Studio-XIAO-p-5864.html
- [S16] Seeed SenseCAP T1000-E product page: https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-Meshtastic-p-5913.html
- [S17] Nordic Thingy:91 X product page and element14 NZ listing: https://www.nordicsemi.com/Products/Development-hardware/Nordic-Thingy-91-X , https://nz.element14.com/nordic-semiconductor/thingy91x/iot-prototyping-platform-arm-cortex/dp/4574822
- [S18] u-blox MAX-M10 product page and product summary (under 25 mW; 24 mW for 2 GNSS at 3 V): https://www.u-blox.com/en/product/max-m10-series , https://content.u-blox.com/sites/default/files/MAX-M10_ProductSummary_UBX-20017987.pdf
- [S19] Espressif low-power guide (ESP32-S3 light sleep 240 µA, deep sleep 7 µA): https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/advanced-development/performance/lowpower/lowpower-fundamental.html
- [S20] Banco Central do Brasil PTAX API, USD sell rate 2026-12-14 = 5.7686: https://olinda.bcb.gov.br/olinda/servico/PTAX/versao/v1/odata/
- [S21] Adafruit LIS3DH STEMMA QT (US$4.95, down to 2 µA, interrupt output, 1.5 g): https://www.adafruit.com/product/2809
- [S22] Adafruit LiPo/Li-ion cells, (a) 1200 mAh: https://www.adafruit.com/product/258 , (b) 2000 mAh: https://www.adafruit.com/product/2011 , (c) 2500 mAh: https://www.adafruit.com/product/328 , (d) 18650 2200 mAh: https://www.adafruit.com/product/1781
- [S23] Operator LTE-M/NB-IoT reports (Claro on 700/1800 MHz in 2,000+ cities; Vivo LTE-M on 700/1800 MHz; TIM NB-IoT only, as of 2019-2020, may be outdated): https://tecnoblog.net/noticias/claro-expande-rede-internet-das-coisas-mais-cidades/ , https://teletime.com.br/19/03/2019/vivo-comeca-operacao-comercial-de-redes-nb-iot-e-lte-m/ , https://tiinside.com.br/16/06/2020/a-ultima-temporada-do-2g/
- [S24] Tractive help center, model guide (DOG 6: 39 g, 71 × 29 × 17 mm, dogs 4 kg and up): https://help.tractive.com/hc/en-us/articles/360001285329-Which-model-is-right-for-me
- [S25] Agência Câmara, 2026-09-11, Lei 15.502/26: https://camara.leg.br/noticias/1304183-fim-da-taxa-das-blusinhas-para-compras-ate-us-50-agora-e-lei
- [S26] CRC-SP, 2026-05-22, on Receita Federal's update of the Compras Internacionais portal (0 % up to US$50, US$30 deduction above, ICMS 17-20 %): https://online.crcsp.org.br/portal/noticias/noticia.asp?c=10966
- [S27] Anatel homologation service (gov.br) and press reports on own-use import: https://www.gov.br/pt-br/servicos/homologar-produtos-de-telecomunicacoes-anatel , https://tecnoblog.net/noticias/anatel-regras-homologacao-importados/
