# Changelog

All notable changes to this project are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [Semantic Versioning](https://semver.org/).

## [0.1.0] — 2026-12-01

First public prototype: ESP32 sensor server and Android monitor app.

### Added

#### ESP32 firmware
- `firmware/gas_monitor_esp32/gas_monitor_esp32.ino`: HTTP server with
  `GET /` status page and `GET /data` JSON endpoint.
- DHT11 (GPIO4), MQ-135 (GPIO32) and MQ-7 (GPIO33) readings.
- Shared status thresholds (Good < 1500 ≤ Caution < 2500 ≤ Hazard).
- `WiFi.setSleep(false)` for responsive polling.
- Wi-Fi credentials kept as `YOUR_WIFI_NAME` / `YOUR_WIFI_PASSWORD` placeholders.

#### Android app
- Dashboard: status card (word, icon, plain-language message), last-updated
  time, four reading cards with "what this means" lines, Refresh FAB and
  pull-to-refresh (SwipeRefreshLayout).
- Custom line chart of the last 30 MQ-135/MQ-7 readings with dashed Caution
  and Hazard guides (no third-party chart library).
- Bottom navigation: Dashboard, History, Settings, plus an About screen.
- History: RecyclerView newest-first, status chips, filter chips
  (All / Caution / Hazard / Offline), CSV export through the Android share
  sheet (FileProvider) and Clear with confirmation dialog.
- Settings: ESP32 address with inline IPv4/hostname validation, poll interval
  (5/10/30 s, default 5), Test connection with exact error reporting,
  read-only threshold display, persisted in SharedPreferences.
- First-run dismissable safety disclaimer (dismissal persisted).
- Alerts: a persistent (non-dismissable) warning notification while any
  reading is beyond Caution, and the phone's alarm tone running continuously
  while the status is Hazard (released when the status drops back or the app
  is closed), plus one-off notifications for offline and recovery. Sharp
  rises are flagged on the dashboard banner.
- CSV log on device: `time,temp_c,hum_pct,mq135,mq135_status,mq7,mq7_status,overall`.
- Offline detection after three consecutive failed polls.
- Accessibility: content descriptions, 48 dp targets, live-region status,
  font scaling, light/dark themes, two-column layout at ≥ 600 dp.
- Local unit tests for status logic, CSV parsing/filtering/trend series,
  address validation, poll intervals and the escalating alert logic
  (persistent warning + hazard buzzer) (43 tests).

#### Documentation
- README, wiring guide, ESP32 setup, Android setup, API reference and the
  safety/limitations document.

### Notes
- Prototype is breadboard-only and USB-powered; sensors are uncalibrated and
  thresholds are placeholders. See `docs/safety.md`.
