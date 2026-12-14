# Connectivity for the tracker in urban Brazil

Ticket: #3. Researched 2026-12-14. Prices are in BRL as of that date and change often; a cell marked
**(unverified)** comes from a secondary source or my own estimate, not from the owner of the fact.

## Question

How does a position report get from Mimi to the VPS in a Brazilian city with no monthly fee, and what is
the cheapest fallback? The city is not chosen yet, so this answers for capitals and large cities and lists
what must be checked on the ground.

## Criteria (from the map, #1)

1. **Latency**: a position at least once a minute while Mimi moves or is away.
2. **Reach**: works anywhere she might run in the city, not only near home.
3. **Monthly cost**: zero is the goal; ~R$10-20/month for a SIM is the accepted fallback.
4. **Device power**: charging every 2-3 days is acceptable.
5. **Self-hosting**: positions land on my own server, not only in a vendor app.
6. **Risk**: how likely it is to break (unofficial APIs, coverage unknowns, carrier rules).

## Options

### A. Apple Find My via OpenHaystack / macless-haystack (BLE beacon)

- A DIY BLE beacon (ESP32 or nRF5x firmware) is found by nearby iPhones, which upload an encrypted
  location to Apple; macless-haystack fetches it with an Apple ID and decrypts it on your server, no Mac
  needed ([macless-haystack README](https://github.com/dchristl/macless-haystack),
  [ESP32 firmware README](https://raw.githubusercontent.com/dchristl/macless-haystack/main/firmware/ESP32/README.md)).
- **Latency**: finders batch their uploads. Median 26 min from sighting to upload in the SEEMOO
  measurement ([Heinrich et al. 2021, §5 and App. B](https://arxiv.org/abs/2103.02282)); average
  ~1245 s (~21 min) on a city walk in the 2025 PoPETs study
  ([Böttger & Matern, Tables 5-6](https://petsymposium.org/popets/2025/popets-2025-0147.php)).
  OpenHaystack itself says the first report can take up to 30 min
  ([README](https://github.com/seemoo-lab/openhaystack)). Fails the 1-minute target by ~20x.
- **Reach**: needs an iPhone passing near her. Apple delivered 5-6x more reports than Google in the
  same study, with a max gap of 95-134 s between sightings on a European city walk (PoPETs 2025).
  iPhone density in Brazilian cities is lower; StatCounter shows Apple at 11.5% of identified mobile
  web traffic in Brazil for Nov 2026, but 58% of traffic is "unknown" vendor, so the real share is
  unclear ([StatCounter](https://gs.statcounter.com/vendor-market-share/mobile/brazil)). **(unverified
  for Brazilian density)**
- **Power**: BLE advertising only; months on a small cell for nRF5x, less for ESP32. The firmware
  README gives no figures **(unverified)**.
- **Cost**: R$0/month.
- **Risk**: unofficial use of Apple's API with your Apple ID; the README calls it "for research purposes
  only" and says self-hosting is not a supported deployment path. Apple can break it any time.

### B. Google Find Hub (ex Find My Device) via GoogleFindMyTools

- ESP32 firmware plus Python scripts register a DIY tag and decrypt its reports; the reports show only
  through the scripts, not Google's app ([GoogleFindMyTools](https://github.com/leonboe1/GoogleFindMyTools)).
- **Latency**: uploads are fast (average ~73-78 s from sighting to availability), but Android finders
  delay uploads for foreign tags by ≥5 min when the screen is off (15 min in power saving), the server
  throttles the owner to one update per 5-10 min after the first hour, and the default "High-traffic
  areas only" mode needs reports from ≥2 distinct phones. Finders also discard sightings within 100 m
  of their own home (PoPETs 2025, §4.2-4.3). Effective rate: one fix per 5-10 min at best.
- **Reach**: Android is the majority in Brazil, but the study found 5-6x fewer reports than Apple even
  where Android had 66% share, partly because the network is often not enabled on new phones.
- **Power / cost**: as A: BLE only, R$0/month.
- **Risk**: experimental code, reverse-engineered API, tags may need re-registering.

### C. LoRaWAN community networks (The Things Network, Helium)

- Brazil uses AU915-928 ([TTN frequencies by country](https://www.thethingsnetwork.org/docs/lorawan/frequencies-by-country/)).
- **TTN coverage**: 39 communities in Brazil (São Paulo, Rio, Curitiba, Recife, Brasília...), most
  marked "Campaign" (not official) and founded 2015-2020; the country page gives no gateway count
  ([TTN Brazil](https://www.thethingsnetwork.org/country/brazil/)). Coverage in any given neighbourhood
  is unknown and likely patchy **(check TTN Mapper on the ground)**.
- **TTN Fair Use Policy**: 30 s of uplink airtime per node per day, 10 downlinks
  ([TTN duty cycle](https://www.thethingsnetwork.org/docs/lorawan/duty-cycle/)). 1440 reports/day leaves
  ~20 ms each, under even SF7 airtime for a GPS payload, so one report a minute all day breaks the
  policy; it fits only if reports are sent while away, a few hours a day **(estimate)**.
- **Helium**: billing is 1 Data Credit (US$0.00001) per 24-byte uplink
  ([Helium docs](https://docs.helium.com/tokens/data-credit/)), so 1440 reports/day is ~US$0.43/month.
  Brazil LoRaWAN coverage is unknown: the Dec 2025 Brazil launch is Wi-Fi offload hotspots with Mambo
  WiFi, not LoRaWAN ([Helium blog](https://www.helium.com/blog/expanding-helium-to-brazil-through-partnership-with-mambo-wifi-international-waitlist-now-live)).
  Earlier LoRaWAN hotspots came via BrDot (2023, [TagoIO](https://tago.io/blog/brdot-selects-tagoio)).
  **(check the Helium explorer for the city)**
- **Latency**: seconds, where there is a gateway. **Power**: low (LoRa TX + GPS).
- **Cost**: R$0 (TTN) to ~R$2-3/month (Helium, unverified exchange rate).

### D. Private LoRa link (Meshtastic or raw LoRa) to my own gateway at home

- Brazil region codes in Meshtastic: `ANZ` or `BR_902`
  ([Meshtastic region by country](https://meshtastic.org/docs/configuration/region-by-country/)).
- **Range**: Meshtastic publishes record distances (166 km) and a site planner, not urban figures
  ([range tests](https://meshtastic.org/docs/overview/range-tests/)). Urban LoRa studies report ~1 km
  in dense obstructed settings, >4 km with line of sight
  ([KU Leuven](https://lirias.kuleuven.be/retrieve/552000)). A collar node at dog height with a tiny
  antenna to a home node: plan on a few hundred metres to ~1-2 km, more if the home node is on a
  roof or a tall building **(estimate; must be measured)**.
- **Latency**: seconds, inside range. Outside range: nothing, which is exactly the escape case.
- **Power**: low. **Cost**: R$0/month, plus a second board as gateway.

### E. Cellular (4G Cat-1, LTE-M, NB-IoT, 2G/3G)

- **2G/3G sunset**: no shutdown date. Since 6 Apr 2025 Anatel certifies only terminals and modules
  with 4G or better (Ato 14430/2024); Anatel says this does not set a network shutdown, which the
  carriers decide ([Teletime](https://teletime.com.br/08/10/2024/anatel-vai-limitar-certificacao-de-equipamentos-2g-e-3g/),
  [TÜV SÜD](https://www.tuvsud.com/en/knowledge-hub/technical-updates/consumer-products-and-retail-essentials/brazil-anatel-act-no-144302024-requires-volte-support-and-bans-3g-only-certification)).
  2028 is talked about but not committed ([Canaltech](https://canaltech.com.br/telecom/brasil-nao-deve-desligar-2g-e-3g-antes-de-2028-entenda-o-processo/)).
  Don't build on a 2G-only module (SIM800 class).
- **4G LTE Cat-1**: rides ordinary 4G, so any prepaid chip works. Modules for Latin America such as the
  SIMCom A7670SA cover LTE B1/2/3/4/5/7/8/28/66 with 2G fallback (datasheet summary via
  [LCSC](https://www.lcsc.com/product-detail/C18548276.html); check the exact variant). 4G covers
  all capitals on all three carriers; street-level quality varies.
- **LTE-M / NB-IoT**: Vivo launched both in 2019 (NB-IoT on 700 MHz, LTE-M on 700/1800 MHz), 400
  municipalities incl. six capitals at the time ([Teletime 2019](https://teletime.com.br/18/09/2019/vivo-expande-cobertura-lpwa-para-cerca-de-400-cidades/));
  Claro sells CAT-M (LTE-M) M2M plans to businesses ([Claro M2M](https://www.claro.com.br/empresas/mobilidade/m2m));
  TIM reported NB-IoT in 3000+ municipalities incl. all capitals ([Tecnoblog](https://tecnoblog.net/noticias/tim-expande-rede-nb-iot-internet-das-coisas/)).
  These are sold as business M2M plans; whether a consumer prepaid chip attaches to LTE-M/NB-IoT is
  **unknown** — don't count on it. NB-IoT has no handover while moving, a poor fit for a dog on the run.
- **Latency**: seconds. Meets the 1-minute target anywhere with 4G.
- **Power**: the heaviest option. GPS tracking plus a Cat-1 radio sending every minute is tens of mA on
  average; a ~1000 mAh cell gives roughly a day of continuous away-mode tracking **(estimate; measure on
  the device)**. It only meets "2-3 days" if the radio and GPS sleep while she is at home.
- **Data volume**: a compact UDP/MQTT report of ~100 B every minute is ~4-5 MB/month even if sent
  24/7; HTTPS with a fresh TLS handshake each time is ~50x that. Either fits any prepaid plan.

#### Cheapest SIMs (checked 2026-12-14)

| Plan | Price | Data | Validity | Source |
|---|---|---|---|---|
| Claro Prezão R$1/dia | R$15 | 5 GB | 15 days (auto-renews) | [Claro](https://www.claro.com.br/celular/planos-pre/prezao) |
| Claro Prezão R$1/dia | R$30 | 17 GB | 30 days | [Claro](https://www.claro.com.br/celular/planos-pre/prezao) |
| Claro, no offer (balance < R$15) | R$2,19/day, **only on days used** | 250 MB/day | per day | [Claro](https://www.claro.com.br/celular/planos-pre/prezao), [Manual do Prezão](https://www.claro.com.br/celular/manual-do-prezao) |
| Vivo Pré cheapest | R$17 | 4 GB | 15 days | [melhorplano.net](https://melhorplano.net/vivo/planos-vivo/vivo-pre-pago) **(unverified; vivo.com.br refused the fetch)** |
| TIM Pré XIP cheapest | R$20 | 6 GB | 17 days | [melhorplano.net](https://melhorplano.net/tim/planos-tim/tim-pre-pago) **(unverified)** |
| 1NCE IoT Lifetime Flat | US$14-15 once (~R$75-90, rate unchecked) | 500 MB + 250 SMS | 10 years | [1NCE price list](https://a.storyblok.com/f/335000/x/7e961024e2/1nce_inc_price_list_en.pdf); Brazil via "Brazil+" on Claro, sold through sales, likely to companies **(unverified)** ([1NCE Brazil+](https://1nce.com/en-us/1nce-connect/coverage/brazil-plus)) |
| M2M resellers | from R$6,20/month for 1 MB; a Vivo M2M 20 MB chip at R$109,90/year | tiny | monthly / yearly | [MobileTime](https://www.mobiletime.com.br/?p=583804) (undated, carrier not named; cf. Arqia's [2018 M2M prepaid launch](https://www.mobiletime.com.br/noticias/14/12/2018/arqia-inicia-a-venda-de-planos-pre-pago-m2m/)), Mercado Livre listing **(unverified, check per seller)** |

Prepaid rules: credits must stay valid at least 30 days and carriers must also offer 90- and 180-day
credits; a new recharge revalidates expired credits; after credits expire the line is suspended in
steps and can be cancelled after a notice period (75 days in the older Anatel guide; a court read the
current rules as 90 days). The current RGC (Res. 765/2023) article was not confirmed
([Anatel doc](https://sistemas.anatel.gov.br/anexar-api/publico/anexos/download/cc8beb95aa113562f7fb3077933f691d),
[normasbrasil](https://www.normasbrasil.com.br/norma/resolucao-765-2023_451747.html),
[TJAM](https://www.tjam.jus.br/index.php/juizados/noticias/15365-operadora-devera-reativar-celular-pre-pago-sem-recarga-cancelado-antes-de-90-dias)) **(partly unverified)**.
A prepaid chip also needs CPF registration (standard; not re-checked here).

**Monthly cost, honestly**: a consumer prepaid plan used every day costs ~R$30/month (Claro R$15 per
15 days), above the R$10-20 target. Two ways under it: (1) Claro without an offer, R$2,19 only on days
the tracker uses data — cellular only on days she is away without me, so a few days a month ≈ R$5-15,
plus keeping the line alive with a recharge before credits expire **(the exact recharge floor needs
checking)**; (2) an M2M/IoT SIM (1NCE Brazil+ or a reseller), a few reais a month if one sells to a
person (CPF).

## Comparison

| | Latency vs 1 min | Reach in the city | Monthly cost | Device power | Own server | Risk |
|---|---|---|---|---|---|---|
| A. Apple Find My (DIY) | ✗ ~20-26 min | Wherever iPhones pass; density in BR unclear | R$0 | Very low | Yes (macless-haystack) | Unofficial API, Apple ID |
| B. Google Find Hub (DIY) | ✗ 5-10 min, needs ≥2 phones | Android-heavy, but few reports in practice | R$0 | Very low | Yes (scripts) | Experimental, throttled |
| C. TTN / Helium | ✓ seconds | Unknown, likely patchy gateways | R$0 / ~R$2-3 | Low | Yes | Coverage; TTN FUP caps 1/min all day |
| D. Private LoRa / Meshtastic | ✓ inside range | ~0.3-2 km from home (est.) | R$0 | Low | Yes | Fails exactly in an escape beyond range |
| E. 4G Cat-1 + prepaid | ✓ seconds | All capitals, 3 carriers | ~R$30 daily use; ~R$5-15 if away-only (Claro per day); less with M2M | Highest (~1 day continuous, est.) | Yes | Carrier price/rule changes |

## Recommendation

**4G LTE Cat-1 is the only link that meets one fix a minute anywhere in the city; make it a hybrid so
cellular runs only when Mimi is away without me, and add a free BLE crowd beacon as the backup.**

- The free networks fail a criterion that outranks cost: Apple and Google crowd networks are 5-26 min
  late, community LoRaWAN coverage in Brazilian cities is unknown, and a private LoRa link goes silent
  exactly when she escapes out of range.
- Tracker at home (home Wi-Fi or BLE near the house): radio and GPS asleep, nothing sent. Away: GPS +
  4G report every minute. This is what lets a Cat-1 tracker reach the 2-3 day charge target and keeps
  cellular days few.
- SIM: first try an M2M/IoT SIM sold to a person (1NCE Brazil+, Vivo/Claro M2M resellers) — a few
  reais a month. Fallback: a Claro prepaid chip with no offer, billed R$2,19 only on days it uses data.
  If walks also need live reports every day, budget ~R$30/month (Prezão R$15/15 days), or decide that
  walks with me don't need live reporting.
- Backup: an Apple Find My beacon (macless-haystack) on the same tracker or as a separate tag costs
  R$0/month and still finds her after the main battery dies, at ~20-30 min delay.

**What would flip it**: a TTN or Helium gateway map showing dense coverage over home and the usual
routes would make LoRaWAN (C) the primary — zero cost, low power — with cellular kept for escapes. A
measured private LoRa range covering the whole neighbourhood would do the same for D.

## Check on the ground once the city is known

1. 4G per carrier at home and on walk routes: Anatel [Painel Cobertura Móvel](https://www.gov.br/anatel/pt-br/dados/qualidade/qualidade-dos-servicos/mapa-cobertura)
   (an estimate) and then a phone with each carrier's chip at street level.
2. Current prepaid prices and the minimum recharge to keep a no-offer line alive, in the carrier app
   for the city's DDD (prices vary by DDD).
3. Whether 1NCE Brazil+ or an M2M reseller sells to a CPF, its price, and which network it uses.
4. TTN gateways ([TTN map](https://www.thethingsnetwork.org/map), TTN Mapper) and Helium hotspots in the
   city; a walk test with a LoRaWAN node if any are near.
5. If a private LoRa link is considered: a range test from the home node to the edges of the usual walks.
6. Real power draw of the chosen 4G module + GPS at one report a minute, measured on the device.
