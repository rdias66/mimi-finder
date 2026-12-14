# Ready-made trackers for Mimi, and pointing them at my own server

Research for [issue #2](https://github.com/rdias66/mimi-finder/issues/2), against the constraints on the
map ([#1](https://github.com/rdias66/mimi-finder/issues/1)). Researched 2026-12-14.

**Question:** which ready-made trackers could do the job for Mimi (15 kg, urban Brazil), and can any of
them report to a self-hosted server instead of the vendor's cloud?

**Answer in one line:** no subscription pet tracker or Bluetooth tag fits; a cheap Chinese 4G LTE Cat-1
pet tracker that speaks Traccar's **watch** protocol can be repointed by SMS to my server. The best
candidate is a **Reachfar RF-V43 "Version B"** (it has Brazil's LTE bands), with a **TKSTAR TK911 Pro 4G**
as runner-up. Each comes with real unknowns (Anatel, the exact bands of a given listing, battery at
1-minute reports), and a ~R$200 test unit settles them.

Exchange rates used below: Banco Central PTAX sell rate, 2026-12-14 closing: **EUR 6.1961**, **USD 5.7686**
([BCB PTAX API](https://olinda.bcb.gov.br/olinda/servico/PTAX/versao/v1/odata/)). The BRL figures are
conversions, not store prices, unless a row says otherwise.

## Criteria (from the map)

In the map's priority order:

1. **Small and secure on the dog:** weight and size on a 15 kg dog, waterproof, hard to pull off.
2. **A position at least every minute** while she moves or is away: real-time cellular, not
   crowd-sourced Bluetooth.
3. **Battery:** 2-3 days between charges at about 1-minute reports is acceptable.
4. **Self-hosted:** can it report to my VPS (Traccar-compatible protocol, server set by SMS or app)?
5. **Cost:** about R$300 of hardware delivered, with zero monthly fees as the goal. The fallback is a
   prepaid or IoT SIM at about R$10-20 a month.
6. **Brazil:** a network that will keep working through the 2G/3G sunset and has Brazilian LTE bands,
   Anatel homologation, and import taxes.

## Brazil context

### 2G/3G sunset

- Brazil has **no official switch-off date** for 2G or 3G. Anatel's Ato 14430/2024 starts the
  transition but "does not yet mean the shutdown" of the networks. Coverage reported no switch-off
  before 2028 ([Canaltech](https://canaltech.com.br/telecom/brasil-nao-deve-desligar-2g-e-3g-antes-de-2028-entenda-o-processo/),
  [Teletime 2024-10](https://teletime.com.br/08/10/2024/anatel-vai-limitar-certificacao-de-equipamentos-2g-e-3g/)).
- Anatel **stopped homologating new 2G/3G-only devices from 2025**. Vivo and TIM are consolidating 2G
  into one network in thousands of cities, about 1,500 of them by March 2025
  ([Teletime 2025-03](https://teletime.com.br/19/03/2025/desligamento-do-2g-e-3g-traz-desafio-e-oportunidade-aposta-links-field/)).
- **Consequence:** treat 2G as legacy fallback only. Buy LTE (Cat-1/Cat-1bis or Cat-M1). *Uncertain:* the
  per-city state of 2G and 3G in my city. That belongs to the coverage-check ticket.

### LTE bands

- Brazil's main LTE bands are **B3 (1800), B7 (2600) and B28 (700)**, used by Claro, TIM and Vivo. Some
  operators also use B1, B5 and B40 ([Tecnoblog](https://tecnoblog.net/responde/quais-as-bandas-de-4g-no-brasil-saiba-a-da-sua-cidade/)).
  Anatel's Spectrum-E shows what each tower is licensed for.
- A Brazilian-market Cat-1 tracker, the TrackMaker 4G Mini, ships with B2/B3/B4/B5/B7/B8/B28/B66, which
  confirms the set (TrackMaker *Manual 4G Mini*, spec section, trackmaker.com).
- **Many Chinese Cat-1 trackers ship a China/Asia band set** (B1/B3/B5/B8 + TDD B38-41). That set has **no
  B7 and no B28**, so the tracker would hang on B3 alone, and B28 is the band that reaches indoors and
  the outskirts. This is the most common way a "4G" import fails here. Check the band list of the
  exact listing.

### Anatel

- Using or selling telecom products without Anatel homologation is not allowed
  ([gov.br service page](https://www.gov.br/pt-br/servicos/homologar-produtos-de-telecomunicacoes-anatel)).
- A natural person may request homologation for a product **for their own use**
  ([Tecnoblog](https://tecnoblog.net/noticias/anatel-fim-taxa-homologacao-fabricantes-usuarios/)).
- *Uncertain:* the current procedure and fee for a personal-use import, and whether customs actually
  holds small Remessa Conforme parcels for it. Older reports cite R$200 and seizure; a newer one says the
  fee was dropped.
- To check a specific model, search Anatel's SCH or *Radar da Telecom* by maker and model.

### Import tax (Remessa Conforme)

Since **2026-05-12**, for a natural person buying on a PRC-certified site (AliExpress is one), Receita
Federal charges:

- **0% Imposto de Importação** up to a customs value of US$50 (product + freight + insurance).
- **60% minus US$30** from US$50.01 to US$3,000.
- **ICMS of 17-20%** by state, always.

Sources: MP 1.357/2026 and Portaria MF 1.342/2026
([Receita: encomendas até US$50](https://www.gov.br/receitafederal/pt-br/assuntos/aduana-e-comercio-exterior/manuais/remessas-postal-e-expressa/problemas-frequentes/encomendas-com-valor-ate-us-50-00),
[Receita news 2026-05](https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/maio/receita-federal-atualiza-o-portal-compras-internacionais-apos-novas-regras-de-tributacao)).

**Consequence:** keep each AliExpress order **at or under US$50 including shipping**. A US$45 tracker then
lands at about US$45 × 1.2 ≈ **R$310**, and at about **R$260** in a 17% state (estimate: ICMS is
computed "por dentro", so the exact figure varies a little).

## Options compared

### 1. Subscription pet tracker: Tractive DOG 6

| Criterion | Finding |
|---|---|
| Size and weight | 39 g, 71 × 29 × 17 mm, IP68, for dogs from 4 kg ([product page](https://tractive.com/en/pd/gps-tracker-dog)) |
| Every-minute position | Yes, LIVE mode. The rate in LIVE is **not stated** on the product page. A third-party sheet says 2-3 s (unverified). |
| Battery | "Up to 6 days" normally, up to 2 weeks with Power Saving Zones. **Battery in LIVE mode is not stated** ([product page](https://tractive.com/en/pd/gps-tracker-dog)). |
| Network | LTE/4G **Cat-1bis**. Tractive's coverage text says "2G and/or LTE (CatM1)". Brazil appears in the [country checker](https://tractive.com/en/c/country-checker), but it is **not** on the help center's officially supported or shipping lists. |
| Self-hosted | **No.** Closed cloud; real-time tracking always needs a subscription ([help center](https://help.tractive.com/hc/en-us/articles/205721161)). |
| Price | €41.40 on promotion, €69 list ≈ **R$257-428** before import. It does not ship to Brazil, so it would come through a reseller or forwarder. *Not found:* a current Brazilian store listing. |
| Monthly fee | €5-13 a month ≈ **R$31-81 a month** ([plans](https://tractive.com/pt/c/plans)) |
| Anatel | *Not found.* |

**Verdict:** best finished product, but it **breaks the monthly-fee goal by 2-4×** and the self-hosted
requirement. It only makes sense as the "buy" fallback if the hack route fails.

### 2. Bluetooth crowd-sourced tags: AirTag, Galaxy SmartTag2, Moto Tag

| Criterion | Finding |
|---|---|
| Size and weight | Small; coin-sized. |
| Every-minute position | **No.** Updates only when a phone of that ecosystem passes by. Apple publishes no interval. Apple says AirTag is "designed exclusively for tracking objects", not pets ([MacRumors 2021](https://www.macrumors.com/2021/04/22/airtags-for-items-not-pets-children/)). |
| Battery | About a year (coin cell). |
| Network | BLE, plus Apple Find My, Samsung SmartThings Find ([Samsung BR](https://news.samsung.com/br/4-maneiras-de-encontrar-seus-pertences-com-o-samsung-galaxy-smarttag2)) or Google Find Hub (Moto Tag). |
| Self-hosted | Partly, and only for Apple's network. [macless-haystack](https://github.com/dchristl/macless-haystack) and [FindMy.py](https://github.com/malmeloo/FindMy.py) fetch Find My reports with an Apple ID. That gives sparse crowd-sourced fixes, not tracking. |
| Price | AirTag **R$369**, 4-pack R$1,249 ([apple.com/br](https://www.apple.com/br/shop/buy-airtag/airtag), 2026-12-14). Moto Tag launched at R$299 and retails around R$240-270 ([Tecnoblog](https://tecnoblog.net/noticias/moto-tag-rastreador-da-motorola-finalmente-chega-ao-brasil/); retail prices not dated, uncertain). SmartTag2: the Samsung BR page showed no price. |
| Monthly fee | None |
| Anatel | AirTag homologated ([Tecnoblog](https://tecnoblog.net/435031/apple-airtag-e-homologado-pela-anatel-para-lancamento-no-brasil/)). Moto Tag homologated ([Tecnoblog](https://tecnoblog.net/noticias/moto-tag-rastreador-da-motorola-ja-pode-ser-vendido-no-brasil/)). |

**Verdict:** fails criterion 2. The idea worth keeping is a **cheap secondary backup** for the hybrid the
map welcomes: dense urban Brazil has plenty of iPhones and Androids.

### 3. Generic Chinese 4G pet and personal trackers (AliExpress / Mercado Livre)

General findings:

- **Self-hosted: yes, for many.** Traccar supports **watch** (port 5093), **h02** (5013), **gt06** (5023)
  and **jt808/huabao** (5015). Its [protocol identification page](https://www.traccar.org/identify-protocol/)
  explains how to tell them apart from raw packets.
- The server is set by SMS. The syntax depends on the firmware, and the default password is usually
  123456. After that, Traccar can **change the reporting interval over the air**. For watch devices,
  Traccar's encoder sends `UPLOAD,<seconds>` as the "position periodic" command, and it also has
  `REMOVE,<on/off>` for the removal alarm
  ([WatchProtocolEncoder.java](https://github.com/traccar/traccar/blob/master/src/main/java/org/traccar/protocol/WatchProtocolEncoder.java)).
- Pointing a tracker at my server cuts it off from the vendor's cloud
  ([Traccar forum, TK911 Pro](https://www.traccar.org/forums/topic/pet-tracker-tk911-pro-4g-working-solution-with-home-assistant/)).
- **Pitfalls:**
  - **Clones.** The same model name covers different boards, priced from €16 to €200
    ([Traccar forum, V43](https://www.traccar.org/forums/topic/v43-4g-gps-tracker-compatible/)).
  - **Listings that flip to the 2G variant at checkout** ([TK911 Pro thread](https://www.traccar.org/forums/topic/pet-tracker-tk911-pro-4g-working-solution-with-home-assistant/)).
  - **China-only band sets** (see LTE bands above).
  - **Anatel:** I found no homologation for Reachfar or TKSTAR (*uncertain*: not searched in SCH by model).
- **Mercado Livre:** "4G" pet collars listed at roughly **R$300-460**, with imported "4G global" units
  from about R$208 (search snippets, December 2026; ML blocked direct fetches, so models and bands are
  unverified). Most ML pet trackers are sold locked to a seller's platform with a yearly fee. One
  example, *The Pet GPS*, bundles one year of service, and Reclame Aqui complaints cite a weak signal and
  the fee ([Reclame Aqui](https://www.reclameaqui.com.br/the-pet-gps/servico-de-assinatura-com-desempenho-insatisfatorio-apos-periodo-inicial_yVQJCY8IHgoUBbip/)).

#### Hack candidates

| | **Reachfar RF-V43, Version B** | **TKSTAR TK911 Pro 4G** | Teltonika TMT250 (reference) |
|---|---|---|---|
| Size and weight | 52 × 42 × 15 mm, **35 g**, IP67 ([UniGuard listing](https://uniguardgps.com/gps-tracker/4g-pet-tracker-v43/)) | *Not found* (pendant-sized collar unit). IP67 per [flespi](https://flespi.com/devices/tk-star-tk911), IPX8 per the TKSTAR manual: conflicting. | 44 × 43 × 20 mm, 40 g, IP67 ([Teltonika](https://teltonika-gps.com/products/trackers/assets-workforce/tmt250)) |
| Battery | 500 mAh, "5-6 days standby". **At 1-minute reports: unknown.** | 500 mAh (base TK911, [flespi](https://flespi.com/devices/tk-star-tk911)). One user saw "more than 24 h, less than 48 h" at **20 s** reports ([forum](https://www.traccar.org/forums/topic/pet-tracker-tk911-pro-4g-working-solution-with-home-assistant/)). At 60 s, plausibly 2-3 days (estimate). | 800 mAh, 8-18 h claimed |
| Network | Version B: LTE-FDD **B1/2/3/4/5/7/8/12/20/28A** (covers B3, B7 and B28), WCDMA, GSM. Version A is the China-style set with **no B28** ([UniGuard](https://uniguardgps.com/gps-tracker/4g-pet-tracker-v43/)). | 4G LTE. **Bands not found.** 2G and 4G variants are sold under one name. | **2G only, end of life** (ordering ended 2025-01-02). Not viable. |
| Traccar protocol | Listed as **watch / 5093** ([Traccar devices](https://www.traccar.org/devices/)) | **watch / 5093** ([forum](https://www.traccar.org/forums/topic/pet-tracker-tk911-pro-4g-working-solution-with-home-assistant/)). TKSTAR's TK915 and TK935 are also listed as watch ([devices](https://www.traccar.org/devices/)). | teltonika (full config tool) |
| Set server | `pw,123456,ip,<host>,5093#`. Reported working on an RF-V43 ([PAJ thread p.6](https://www.traccar.org/forums/topic/configure-paj-pet-finder-4g-for-traccar/page/6/)). One forum user recommends zero-padding IP octets ([Traccar forum](https://www.traccar.org/forums/topic/vimel-3g-gps-tracking-sos-pendant/)). | `adminip123456 <host> <port>`, then `upload123456 <seconds>`. Reported working with a domain name; one user's interval change did not apply. | — |
| Price | €16-55 seen by forum users (≈ R$100-340, old posts). Resellers charge US$90-138. **Current AliExpress BRL price not verified.** | Alibaba lists US$25-30 per unit in bulk. **Current AliExpress BRL price not verified.** | — |
| Anatel | *Not found* | *Not found* | Other Teltonika models are homologated ([Teltonika](https://www.teltonika-gps.com/pt/newsroom/rcm-and-anatel-certification-updates)) |
| Known issues | One user (about 6 years ago) reported a poor GPS lock and a buggy app on a probable clone | Commands vary with firmware. Not on Traccar's device list by name. | — |

Other Traccar-listed families worth knowing:

- **ReachFar RF-V47** is listed as watch/5093 ([Traccar devices](https://www.traccar.org/devices/)). Specs
  not checked.
- **PAJ PET Finder 4G** (an EU brand) works via h02 or huabao after an SMS IP command, and newer firmware
  needs a password or reflash ([forum](https://www.traccar.org/forums/topic/configure-paj-pet-finder-4g-for-traccar/page/6/)).
  It is less attractive.

## Recommendation

**Hack a Reachfar RF-V43, Version B** (the variant with LTE B28/B7/B3) onto a self-hosted Traccar, on the
watch protocol, port 5093.

It wins on:

- **Criterion 1:** 35 g, IP67.
- **Criterion 4:** listed by Traccar, and a user repointed one by SMS.
- **Criterion 6:** it is the only cheap pet unit found whose **published** band list covers Brazil's
  three LTE bands.
- **Criterion 5:** it is in the R$100-340 range under the US$50 tax-free limit. That makes it the cheapest
  route to a real every-minute tracker with no vendor fee, leaving only a prepaid SIM.

What is still open, to settle with **one test unit (keep the order ≤ US$50)**:

- **Battery at 60 s reports.** The 500 mAh cell may give only 1-2 days. If so, add motion- or
  home-Wi-Fi-gated reporting, which is the map's reporting-behaviour ticket.
- **Which board actually arrives:** a clone, Version A, or a model that doesn't speak watch. Check the
  module and bands from the unit's version reply (the exact SMS command is unverified for this model)
  and the first packets on Traccar's port 5001/5093.
- **Anatel:** no homologation found. For personal use, the self-homologation route exists, but its
  current cost and process are uncertain.

**Runner-up: TKSTAR TK911 Pro 4G.** Its server change is better documented (`adminip`, `upload`) and
Home Assistant users run it. It loses only because its LTE band list is unpublished and its listings
mix 2G and 4G.

**What would flip the choice:**

- An RF-V43 that arrives without B28 or with a weak GPS lock flips it to the TK911 Pro.
- If neither holds 1-minute reports for 2 days, it flips to the DIY dev-board route, or to Tractive
  (≈R$31-81 a month, closed) as the "just buy it" option.
- Separately, a ~R$250-370 BLE tag (Moto Tag or AirTag) is a cheap backup layer, but it is never the
  main tracker.

## Not covered here

- Prepaid or IoT SIM prices and real coverage: the coverage-check ticket.
- Mount and anti-removal enclosure: tested on Mimi with a dummy first, per the map.
