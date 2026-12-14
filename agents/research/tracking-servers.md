# Research: self-hosted tracking server and tracking page

Ticket: #5. Map: #1. Researched 2026-12-14.

**Question:** what self-hosted software should receive Mimi's position reports and show her live on
a phone browser?

Legend: **[src]** = stated by a primary source (linked). **[code]** = read in the project's source
code. **[inf]** = my inference, not stated anywhere. **[?]** = unknown or uncertain, check before
relying on it.

## Criteria (from map #1)

1. **Device routes out of the box**: the tracker route is still open (bought GT06/H02 tracker,
   phone-style HTTP client on a dev board, LoRaWAN, Find My / haystack tag). The server should not
   close any route.
2. **Live map on a phone browser** with at least one fix per minute.
3. **History** (walk tests, escape test review).
4. **Geofences and alerts**: "left home" and "low battery", delivered by Telegram or push.
5. **Read-only share link** for family.
6. **Access control**: the repo is public and live coordinates are private.
7. **Small VPS footprint**: RAM and image size.
8. **Maintenance burden** and **licence**.

## Options

### Traccar (server + traccar-web)

- **Licence and activity:** Apache-2.0, Java; latest release v6.18.1 on 2026-12-03; web UI
  `traccar/traccar-web` is also Apache-2.0 and active. [src](https://github.com/traccar/traccar),
  [code: GitHub API]
- **Protocols:** README claims "more than 200 GPS protocols and 2000+ models"
  [src](https://github.com/traccar/traccar). 269 `*Protocol.java` classes in the source tree [code].
  Default ports in
  [`ProtocolConfig.java`](https://github.com/traccar/traccar/blob/master/src/main/java/org/traccar/config/ProtocolConfig.java)
  [code]:
  - GT06: 5023. H02: 5013. Watch (cheap kids' and pet "watch" trackers): 5093.
  - OsmAnd (HTTP GET/POST with `id`, `lat`, `lon`, `timestamp`, `speed`, `batt`): 5055
    [src](https://www.traccar.org/osmand/). Used by the Traccar Client phone app and trivial to send
    from an ESP32 or any HTTP client.
  - OwnTracks JSON over HTTP: 5144. The decoder reads `lat`, `lon`, `tst`, `batt` and more
    ([decoder](https://github.com/traccar/traccar/blob/master/src/main/java/org/traccar/protocol/OwnTracksProtocolDecoder.java)) [code].
  - **LoRaWAN, The Things Stack webhook:** `TtnHttpProtocol` on 5261 takes the TTS v3 JSON uplink
    and reads `decoded_payload` (`latitude`/`longitude` or `gps_*` objects), so the payload formatter
    has to run on TTS
    ([decoder](https://github.com/traccar/traccar/blob/master/src/main/java/org/traccar/protocol/TtnHttpProtocolDecoder.java)) [code].
    No ChirpStack or Helium decoder found [code]; [inf] a small adapter or an OsmAnd-format HTTP
    integration would bridge them.
  - **MQTT:** only as ingest for two specific vendor protocols (PUI, IOTM, which extend
    `BaseMqttProtocolDecoder`). There is no generic MQTT ingest [code]. MQTT *forwarding* of
    positions and events exists (`PositionForwarderMqtt`, `EventForwarderMqtt`) [code].
  - **Find My / haystack:** not supported natively [src](https://www.traccar.org/protocols/). Only an
    unmaintained third-party bridge (`dgliwka/find-my-traccar`, last push 2023-12) [code: GitHub
    search].
- **Live map / history:** the web UI shows live positions and replays history. Reports include
  route, events, trips, stops and GPX/CSV export (`reports/*Provider.java`) [code]. [inf] The React
  web app works in a phone browser; the official Traccar Manager app also exists but is out of scope
  (no native apps).
- **Geofences and alerts:** server-side events include Geofence Entered/Exited, Device
  Moving/Stopped, Status Online/Offline, Device Inactive and alarms (Low Battery, Low Power, SOS,
  Tampering, Geofence) [src](https://www.traccar.org/documentation/events/). Channels: web, email,
  push via Firebase or the Traccar Manager app, SMS, **Telegram** (bot key and chat id), WhatsApp
  [src](https://www.traccar.org/notifications/).
- **Share link:** built in. `ShareResource` creates a temporary **read-only** user for one device
  (or group) with an expiration and returns a token link. Commands and reports are off for that user
  unless enabled in config (`web.shareDevice.commands` / `.reports`). It can be disabled server-wide
  (`DEVICE_SHARE_DISABLE`) [code](https://github.com/traccar/traccar/blob/master/src/main/java/org/traccar/api/resource/ShareResource.java).
  The read-only user and token flow is also documented [src](https://www.traccar.org/user-management/).
  Revoke the link by deleting the temp user (forum report) [?].
- **Access control:** users, admin and manager roles, read-only users
  [src](https://www.traccar.org/user-management/). TOTP 2FA (`totpKey`, schema 5.10) and OIDC login
  [code]. **Caveat [inf]:** GT06/H02 cheap trackers send plain unauthenticated TCP identified only by
  IMEI. Anyone who learns the IMEI and the port can inject fake positions. HTTP protocols (OsmAnd,
  TTN, OwnTracks) can sit behind a TLS reverse proxy.
- **VPS footprint:** image `traccar/traccar`, ~226 MB compressed (amd64/arm64) [code: Docker Hub
  API]. The Docker guide publishes 8082 (web) and 5000-5300 TCP/UDP, and says the default H2 database
  "is not recommended for production"; it suggests MySQL for small servers
  [src](https://www.traccar.org/docker/). **RAM [?]:** no official figure found. Maintainers on the
  forum say 512 MB minimum, 1 GB recommended, 2 GB for comfort with the new web UI
  ([forum](https://www.traccar.org/forums/topic/traccar-system-requirements2/),
  [forum](https://www.traccar.org/forums/topic/minimum-resources-to-run-an-instance-with-the-new-interface/)).
  Measure on the real VPS.
- **Maintenance:** one JVM container plus a DB. Frequent releases; pull the image to update. [inf]
  Low effort for one device; publish only the ports actually used rather than 5000-5300.

### OwnTracks (Recorder + Frontend)

- **Licence and activity:** Recorder GPL-2.0-or-later (LICENSE file), C, release 1.0.7 on
  2026-11-19. Frontend MIT, Vue, last release v2.15.3 on 2024-06-15 (repo still pushed 2026-11)
  [code: GitHub API, LICENSE].
- **Protocols:** OwnTracks JSON only, via **MQTT** subscribe (default broker localhost:1883) or
  **HTTP POST** to `/pub` [src](https://github.com/owntracks/recorder). Built for the OwnTracks phone
  apps [src](https://owntracks.org/booklet/). No GT06/H02, no LoRaWAN, no Find My [inf: none
  mentioned in docs]. A dev board can post OwnTracks JSON itself, and a LoRaWAN or haystack bridge
  would need custom glue.
- **Live map / history:** Recorder ships a live map over WebSocket, a last-positions table and
  GeoJSON point/track pages [src](https://github.com/owntracks/recorder). Frontend adds last-location
  map with accuracy circle and battery, history as points or lines, and a heatmap
  [src](https://github.com/owntracks/frontend). Phone-browser layout not stated [?].
- **Geofences and alerts:** fences in the phone app are evaluated on the device
  [src](https://owntracks.org/booklet/features/waypoints/). The Recorder also evaluates server-side
  fences from `.otrw` files and calls a Lua `otr_transition` hook
  [src](https://github.com/owntracks/recorder/blob/master/doc/FENCES.md). Lua can only log, store
  or `otr.publish` to MQTT, and has no HTTP call; notifications need an extra tool such as mqttwarn
  [src](https://github.com/owntracks/recorder/blob/master/doc/HOOKS.md). Low-battery alerts are DIY.
- **Share link:** "views" expose a limited slice of data, optionally with Digest auth
  [src](https://github.com/owntracks/recorder). No expiring token links [inf].
- **Access control:** none on the main UI or API. The built-in server is plain HTTP, and the docs
  recommend an nginx reverse proxy with TLS and basic auth [src](https://github.com/owntracks/recorder).
  The Frontend docs describe no auth [src](https://github.com/owntracks/frontend).
- **VPS footprint:** smallest of all. Recorder image ~16 MB and Frontend ~21 MB compressed [code:
  Docker Hub API]. Plain files plus LMDB, no external DB, "easy to install and operate even on
  low-end hardware" [src](https://github.com/owntracks/recorder). RAM not stated [?]; [inf] tens of
  MB. HTTP mode in Docker is "not recommended" because Friends is hard to configure there
  [src](https://github.com/owntracks/recorder).
- **Maintenance:** Recorder + Frontend + reverse proxy (+ MQTT broker and mqttwarn for alerts). More
  pieces to wire, each very light.

### Small custom service

- **Protocols:** whatever is written. HTTP/JSON is a few dozen lines; GT06 binary parsing and
  replies, TTS webhooks or haystack decryption are each real work [inf].
- **Live map / history / alerts / share link / auth:** all to build (Leaflet + OSM tiles, a SQLite
  table, a Telegram Bot API call, signed share tokens) [inf].
- **VPS footprint:** smallest possible (one Go binary, tens of MB RAM) [inf].
- **Maintenance:** everything is ours: security of auth and share tokens, upgrades, bugs. Worth it
  only if the chosen route needs something no server offers (for example a Find My fetcher), and even
  then a small adapter that feeds Traccar is less code [inf].

### Other credible options

- **macless-haystack** (AGPL-3.0, ~2.3k stars, active): fetches Find My reports for DIY OpenHaystack
  tags without a Mac. Needs an Apple ID with 2FA and an Anisette container, runs as Docker
  (`christld/macless-haystack`). The supported frontends are its GitHub Pages web app or an Android
  app; self-hosting the web build "is not a supported deployment path"
  [src](https://github.com/dchristl/macless-haystack). It is a **fetcher, not a tracking server**: no
  geofences, alerts or share links [inf]. [?] Find My report latency for one fix per minute is
  unverified and is a question for the device-route research. `hybridgroup/go-haystack` is a Go
  alternative for the same route [code: GitHub search].
- **Dawarich** (AGPL-3.0, ~11k stars): a Google-Timeline replacement taking OwnTracks, Overland and
  GPSLogger input, with family sharing. Its README warns "Expect frequent updates, bugs, and
  breaking changes" [src](https://github.com/Freika/dawarich). It is built for personal history, not
  live alerting [inf]: a poor fit.

## Comparison

| Criterion | Traccar | OwnTracks Recorder + Frontend | Custom service |
|---|---|---|---|
| GT06 / H02 / Watch trackers | Yes, 5023 / 5013 / 5093 [code] | No | Build it |
| HTTP from a dev board or phone | OsmAnd 5055, OwnTracks 5144 [code][src] | OwnTracks JSON `/pub` [src] | Yes (trivial) |
| MQTT ingest | Only PUI/IOTM vendor protocols [code] | Yes, native [src] | Build it |
| LoRaWAN | TTS webhook (5261) [code]; ChirpStack needs glue | Glue needed | Build it |
| Find My / haystack | No (stale 3rd-party bridge) | No | Adapter around macless-haystack |
| Live map on phone browser | Yes (traccar-web) [inf: responsive] | Yes, live map + Frontend [src] | Build it |
| History | Replay, trips/stops reports, GPX [code] | Tracks, heatmap [src] | Build it |
| Geofence alerts | Server-side, built in [src] | Server-side fences + Lua; needs MQTT + mqttwarn [src] | Build it |
| Low-battery alert | Built-in alarm event [src] | DIY in Lua [inf] | Build it |
| Telegram / push | Telegram, Firebase push, email, SMS, WhatsApp [src] | Via mqttwarn [src] | Build it |
| Read-only family link | Built-in expiring read-only share [code] | Views + Digest auth [src] | Build it |
| Access control | Users, roles, read-only, TOTP, OIDC [src][code] | Reverse proxy only [src] | Build it |
| Image size | ~226 MB [code] | ~16 + 21 MB [code] | Tiny [inf] |
| RAM | 0.5-2 GB, forum figures [?] | Very low, not stated [?] | Tiny [inf] |
| Licence | Apache-2.0 | GPL-2.0+ / MIT | Ours |
| Maintenance | 1 app + DB, active releases | 3-4 small parts | Everything |

## Recommendation

**Traccar**, with MySQL or PostgreSQL, behind a TLS reverse proxy for the web UI and any HTTP ingest
port.

Deciding criteria:

1. **It keeps every device route open but one.** GT06/H02/Watch trackers bought off Mercado Livre,
   an ESP32 or phone posting OsmAnd/OwnTracks HTTP, and LoRaWAN via The Things Stack all work with
   no code. Only Find My needs a bridge, and that is true of every option.
2. **Alerts and family sharing are built in:** geofence exit and low battery events to Telegram,
   plus an expiring read-only share link. OwnTracks needs Lua + MQTT + mqttwarn for the same, and a
   custom service needs all of it written.
3. **Access control fit for a public repo:** real users, read-only roles and TOTP, versus a
   reverse-proxy password in front of OwnTracks.

The cost is RAM: plan for about 1 GB free for Traccar plus its DB [?]. Measure it on the VPS when
the server ticket comes up.

**What would flip it to the runner-up (OwnTracks):** the VPS has under ~512 MB free, and the device
route is an ESP32 or phone sending OwnTracks JSON/MQTT, and alerts are dropped or done in a few
lines of Lua. **What would flip it to a custom service:** the chosen route is Find My only. Even
then, first consider a small adapter that polls macless-haystack and posts OsmAnd-format reports to
Traccar.

**Security note for the device ticket:** if a GT06/H02 tracker is chosen, its TCP feed is
unauthenticated and unencrypted [inf]. Open only that one port, and treat the IMEI as a secret (it
never goes in the repo).

## Open questions

- Real Traccar RAM use with one device on the target VPS (measure).
- Whether traccar-web's layout is comfortable on a phone (try the demo server).
- How to revoke a Traccar share link early (forum says delete the temp user) [?].
- Find My report latency for the haystack route (device-route research, not this ticket).
