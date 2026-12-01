# GasMonitor — Poultry Shed Environment Monitor

GasMonitor is an experimental air-quality monitor for a poultry shed, built as
a side project around an **ESP32** reading a **DHT11** (temperature/humidity),
an **MQ-135** (general air quality / ammonia-type) and an **MQ-7** (carbon
monoxide-type) sensor. The ESP32 serves a small JSON API over Wi-Fi, and the
**Android app** (Kotlin, Material Design) polls it to show live readings with
plain-language status, alerts you when levels rise, keeps a CSV history you can
export, and detects when the device goes offline. It is a learning tool for
observing trends — **not a certified safety device**.

> **⚠️ Read [docs/safety.md](docs/safety.md) before using this anywhere near
> animals or people.** The sensors are uncalibrated, the thresholds are
> placeholders, and H₂S sensing is not implemented.

## Status

**Prototype. Breadboard only.**

- The hardware lives on a solderless breadboard, USB-powered, with loose wires.
- There is no enclosure, no battery and no permanent installation.
- The sensors are **uncalibrated**; thresholds (1500 / 2500) are arbitrary
  placeholders.
- Software side: the Android app builds and its unit tests pass; firmware is
  flashed manually from the Arduino IDE.

## Features

- **Live readings** — temperature, humidity, MQ-135 and MQ-7 values, refreshed
  every 5/10/30 seconds with pull-to-refresh and a Refresh button.
- **Status at a glance** — Good / Caution / Hazard / Offline shown as a large
  status card with an icon **and** a plain-language message (never colour
  alone), plus a per-sensor card explaining what each value means.
- **Alerts** — a **persistent** (non-dismissable) warning notification while
  any reading is beyond Caution, and the phone's **alarm tone running
  continuously** while the status is Hazard (it stops as soon as the status
  drops back). Plus one-off notifications when the device goes offline and
  when it comes back; sharp rises are flagged on the dashboard banner.
- **History log** — every reading appended to a CSV on the phone, shown in a
  filterable list (All / Caution / Hazard / Offline), exportable through the
  Android share sheet and clearable with confirmation.
- **Offline detection** — after three failed polls the dashboard switches to
  Offline (cloud-off icon), clears stale values and logs the outage; it
  announces recovery.
- **Trend chart** — last 30 MQ-135 and MQ-7 readings drawn with a custom view,
  with dashed Caution and Hazard guide lines.
- **Accessibility & themes** — 48 dp touch targets, content descriptions,
  live-region status announcements, font scaling, light and dark themes, and a
  two-column layout on wide (≥ 600 dp) screens.

## Repository structure

```
Farm_Environment_Monitor/
├── .gitignore
├── LICENSE
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── firmware/
│   └── gas_monitor_esp32/
│       └── gas_monitor_esp32.ino     # ESP32 web/JSON server (placeholders for Wi-Fi)
├── docs/
│   ├── wiring.md                     # Parts list, pin map, breadboard layout, dividers, power
│   ├── setup-esp32.md                # Arduino IDE, board package, libraries, flashing, IP
│   ├── setup-android.md              # Android Studio, USB debugging, address, troubleshooting
│   ├── api.md                        # GET /data endpoint, fields, examples
│   └── safety.md                     # Safety statement and limitations — read first
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/example/gasmonitor/   # Kotlin sources (UI + data logic)
│       │   └── res/                           # Layouts, strings, icons, themes
│       └── test/                              # Local unit tests (JUnit)
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
└── gradlew.bat
```

## Quick start

Do it in this order — the app needs something to talk to.

### 1. Flash the ESP32 firmware

1. Follow **[docs/setup-esp32.md](docs/setup-esp32.md)**: install the Arduino
   IDE, the ESP32 board package, and the *DHT sensor library* + *Adafruit
   Unified Sensor*.
2. Wire the hardware per **[docs/wiring.md](docs/wiring.md)**.
3. Open `firmware/gas_monitor_esp32/gas_monitor_esp32.ino` and replace
   `YOUR_WIFI_NAME` / `YOUR_WIFI_PASSWORD` **locally** — never commit real
   credentials.
4. Select **ESP32 Dev Module** and your COM port, upload, then read the IP
   address in the Serial Monitor at **115200 baud**.
5. Check `http://<ip>/data` in a browser (see [docs/api.md](docs/api.md)).

### 2. Run the Android app

1. Follow **[docs/setup-android.md](docs/setup-android.md)**: install Android
   Studio, enable USB debugging, open this project and press ▶ Run.
2. In the app's **Settings** tab, enter the ESP32's IP address (an inline
   error appears if it is invalid) and press **Test connection**.
3. Pick a poll interval (5 s default). The Dashboard now shows live readings,
   and **History** fills up as readings arrive.

## Documentation

| Document | Contents |
|---|---|
| [docs/safety.md](docs/safety.md) | **Safety statement, limitations, calibration warnings — read first** |
| [docs/wiring.md](docs/wiring.md) | Parts list, ESP32 pin map, sensor wiring, breadboard layout, voltage dividers, power |
| [docs/setup-esp32.md](docs/setup-esp32.md) | Arduino IDE, ESP32 board package, libraries, upload, finding the IP |
| [docs/setup-android.md](docs/setup-android.md) | Android Studio, USB debugging, running, setting the address, Offline troubleshooting |
| [docs/api.md](docs/api.md) | The `/data` endpoint, JSON fields, examples |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each release |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |

## Roadmap

- [ ] **Calibration** — clean-air baselines and vet/extension-office advice to
  replace the placeholder thresholds
- [ ] **MQ-137 ammonia sensor** — a more targeted NH₃ indicator
- [ ] **SCD40 CO₂ sensor** — true CO₂ (NDIR) readings for ventilation insight
- [ ] **Battery power** — run the ESP32 without USB
- [ ] **Buzzer** — a local audible alarm, independent of the phone
- [ ] **Enclosure** — move off the breadboard into a permanent, protected build

## Known limitations

- **Uncalibrated** — not a certified gas detector; thresholds are placeholders
  ([safety.md](docs/safety.md)).
- **Not gas-specific** — MQ-135/MQ-7 react to many gases; they do not identify
  ammonia, H₂S or CO specifically.
- **H₂S is not implemented** — assume H₂S may be present regardless of what
  the app shows.
- **Breadboard prototype** — loose wires, USB power only, no enclosure.
- **Local only** — data is a CSV on one phone; no cloud, no remote access.
- **MQ sensor drift** — readings move with temperature, humidity and sensor
  age; long warm-up needed.
- **DHT11 accuracy** — roughly ±2 °C / ±5 %RH.

## License

MIT — see [LICENSE](LICENSE). The copyright line currently reads
**"YOUR NAME"**: replace it with your name before publishing.

## How to contribute

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for the
basics (branch, keep the JSON contract intact, never commit credentials, run
the tests). Open an issue to discuss larger changes first.
