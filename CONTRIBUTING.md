# Contributing

Thanks for your interest in GasMonitor. This is a small side project, so
keep contributions focused and easy to review.

## Getting started

1. Fork the repository and create a branch from `main`
   (`git checkout -b feature/my-change`).
2. Firmware changes: follow [docs/setup-esp32.md](docs/setup-esp32.md).
3. App changes: open the project in Android Studio; run the checks below
   before pushing.

## Ground rules

- **Never commit credentials.** Wi-Fi names and passwords stay out of the
  repository — the firmware must always contain `YOUR_WIFI_NAME` /
  `YOUR_WIFI_PASSWORD`. Also keep `local.properties` (it is gitignored) and
  anything else with personal data uncommitted.
- **Do not break the JSON contract.** The `/data` field names are depended on
  by the app and the CSV log. If the contract must change, update the firmware,
  `ReadingRepository.kt`, `docs/api.md` and the tests in the same PR.
- **Do not change the status thresholds casually** (1500 / 2500). They are
  placeholders shared by firmware and app; calibration is tracked in the
  roadmap. See [docs/safety.md](docs/safety.md).
- **Safety wording matters.** Do not soften or remove the disclaimers in
  `docs/safety.md`, the README or the app's first-run notice.

## Code style and checks

- Kotlin: follow the existing style (official Kotlin style), keep UI text in
  `strings.xml`, and keep accessibility attributes (contentDescription, 48 dp
  targets) on new UI.
- Before you push, run:

  ```
  gradlew testDebugUnitTest
  gradlew assembleDebug
  ```

  Both must pass; add or update unit tests for new logic.
- For firmware, keep the sketch self-contained (no secrets, no extra
  libraries beyond the DHT ones already documented).

## Pull requests

- Describe **what** changed and **why**, and note any user-visible change.
- Link related issues.
- Keep PRs small; separate refactors from features.

## Reporting bugs

Open an issue with: what you expected, what happened, your ESP32/board type,
wiring (or a photo), firmware output from the Serial Monitor, and the app's
debug line (last OK time, failure count, error). Never paste real Wi-Fi
credentials — redact them first.
