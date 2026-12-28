# Epsom Wall Board

A wall-mounted home dashboard on an **M5Stack Tab5** (ESP32-P4), hung near Epsom
station. Five pages, swipe left and right between them:

- **Morning** — live Epsom (`EPS`) departures with an All / London toggle, a
  "leave in X min" countdown, clock, weather at a glance, TfL tube status for the
  onward leg, and an "overhead now" plane chip. Tap a train for its stops, or a
  tube line for the reason behind its status.
- **Radar** — a live plane radar centred on home, with 10, 20 and 40 nm ranges.
  Tap a plane for its type, altitude, speed and route. Heathrow and Gatwick are
  both about 11 nm away, so there is always traffic.
- **Buses** — a street map of the eight TfL stops within 300 m of the station, and
  the next arrivals at each. TfL routes only.
- **Weather** — the next 24 hours of temperature and rain chance.
- **Sky** — the stars, planets, Sun and Moon over Epsom right now, day or night.

Swipe down on any page to change the brightness.

No server, no proxy, no Home Assistant. The device talks to the public APIs
directly. The original specification is in **[PLAN.md](PLAN.md)**.

---

## Status

Phases 0 to 7 of `PLAN.md` are built, apart from the go-now chime in Phase 7. The
Buses, Weather and Sky pages were added along the way.

From Phase 8, stale-data warnings and retry backoff are in. Still to do:

- night mode
- the on-device web settings page
- over-the-air updates
- the automatic return to the Morning page

---

## Set up credentials

```bash
cp .env.example .env    # then edit it
```

| Setting | Needed? | What it is for |
|---|---|---|
| `WIFI_SSID`, `WIFI_PASSWORD` | Yes | Your Wi-Fi. **2.4 GHz only.** |
| `RAIL_DATA_KEY` | For trains | "Live Departure Board" from the [Rail Data Marketplace](https://raildata.org.uk/). Approval can take days, so start here. |
| `TFL_APP_KEY` | Optional | Tube status and buses, from the [TfL API portal](https://api-portal.tfl.gov.uk/). Without it the board calls TfL without a key. |
| `HOME_LAT`, `HOME_LON` | Optional | The radar centre. Left empty, it is Epsom station. Only a position rounded to about 1 km is sent to any API. |

The build works with the placeholders still in place. Without a rail key, the
Morning page says that it needs one, and everything else carries on.

`.env` is gitignored. Other settings, such as the walk to the station, the tube
lines and the polling intervals, are in `main/config.h`.

---

## Build and flash

Needs **ESP-IDF ≥ 5.4** (developed against 5.5), plus `cmake` and `ninja`
(`brew install cmake ninja` — ESP-IDF's own installer does not supply them on
macOS).

```bash
. ~/esp/esp-idf/export.sh
idf.py set-target esp32p4
idf.py build
idf.py -p /dev/cu.usbmodem2101 -b 115200 flash
```

Two things that are not optional, both explained in the skill:

- **Flash at 115200.** 460800 has failed mid-write on this hardware, leaving a
  half-written flash that looks like a code bug.
- **After flashing, do not open the serial port.** On this board that resets the
  P4 into ROM download mode and stops the app. See below.

---

## Read this before you debug anything

Three traps on this board cost days on the previous Tab5 project, and all three
present as "your code is broken" when it is not. They are written up in
`.claude/skills/tab5-board/` — Claude Code loads it automatically in this
directory, and it is worth reading yourself too.

**Opening the serial port stops the firmware.** Opening `/dev/cu.usbmodem*`
resets the P4 into ROM download mode: screen dark, no logs, nothing running.
Verified with a passive open that never asserted DTR or RTS. So you cannot
monitor a running app — flash it, then leave the port alone and read the
*screen*: **the display is the debugging channel.** The status panel on the Radar
page shows Wi-Fi, the age of each data source, battery, memory, and why the board
last restarted. A crash also leaves a core dump in flash, which
`idf.py coredump-info` can read.

**`sdkconfig.defaults` is ignored once `sdkconfig` exists.** Silently, with a
successful build. Regenerate and diff rather than hand-editing.

**A Wi-Fi failure may not be about Wi-Fi.** It runs on an on-board ESP32-C6 over
SDIO, and the slave reset polarity is inverted from the board default on this
hardware. `sdkconfig.defaults` already sets it. If that setting is lost, the
symptom (`send_op_cond` → `0x107`) looks exactly like dead silicon.

---

## Tests

The parsers, the train and bus logic, the route cache, and the geography and
astronomy maths are plain C, tested on the computer with saved API responses from
`test/fixtures/`. No board is needed, only ESP-IDF for its copy of cJSON:

```bash
test/run_host_tests.sh
```

---

## Where this differs from PLAN.md

**1. Aircraft come from adsb.fi first.** The plan names adsb.lol, but its
anonymous allowance of 500 requests a day lasted about 83 minutes at one poll
every 10 seconds. It is now only the fallback.

**2. Credentials come from `.env`, not `secrets.h.example`.** `tools/gen_secrets.py`
reads `.env` and generates a header into the *build* directory. The thing you
edit is never a source file, real environment variables take precedence (so a key
need not touch disk), and there is no committed file one `git add -A` away from
carrying a real value. `.gitignore` still excludes `secrets.h` in case anyone
takes the plan's route.

**3. There is no shared `board_state`.** Each data source keeps its own latest
result, and the pages take a copy of it.

**4. Buses cover every TfL stop within 300 m,** on their own page, rather than one
stop on the Morning page.

The plan's choice of BSP 1.3.x stands: it picks the panel at runtime and supports
both the ILI9881C and the newer ST7121. An earlier Tab5 project pins `==1.2.0`,
which lacks the ST7121. **Do not copy that pin here.**

---

## How the display avoids tearing

The panel is **720×1280 portrait** in hardware and this UI is **1280×720
landscape**, so every frame is rotated, and the BSP refuses to double-buffer the
framebuffer while software rotation is on. It is tear-free portrait *or* landscape
with a tear window, not both. So tearing is kept small rather than eliminated:

- **The radar moves small objects, not the whole scope.** Rings and runways are
  static, and each aircraft is its own small image, moved only when its position
  on screen changes.
- **A swipe cuts straight to the next page** instead of sliding.
- **The sky chart redraws every 5 minutes,** and only while it is on screen.
- **Rotation runs on the P4's 2D accelerator** (`CONFIG_LVGL_PORT_ENABLE_PPA=y`),
  and the panel's DMA gets priority for the memory.

The reasoning is in `.claude/skills/tab5-board/references/display.md`.

---

## Layout

```
main/
  app_main.c    start-up
  config.h      non-secret settings
  data/         one poller and parser per source, the route cache, bus stops and map
  geo/          projection, distance, bearing, runways
  hw/           battery and charger
  net/          Wi-Fi, HTTPS + JSON, network time
  sky/          astronomy and the star catalogue
  sys/          restart and crash records, saved settings
  ui/           the five pages, brightness control, status panel
test/           host tests and saved API responses
tools/          gen_secrets.py, and the scripts that generate the committed
                map, bus stop, runway and star data
```

`.claude/skills/tab5-board/` holds hard-won knowledge about this board. **Read it
before running `idf.py`.**

---

## Data sources

| Data | Source |
|---|---|
| Trains | National Rail Darwin, via the Rail Data Marketplace |
| Tube and buses | TfL Unified API |
| Aircraft | [adsb.fi](https://adsb.fi) (personal, non-commercial use), with adsb.lol as the fallback |
| Flight routes | adsbdb |
| Weather | Open-Meteo |
| Street map | © OpenStreetMap contributors, ODbL |
| Runways | OurAirports |
| Stars | Yale Bright Star Catalogue |
