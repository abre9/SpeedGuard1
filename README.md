# SpeedGuard – Smart Driving Assistant

Android app (Kotlin, Jetpack Compose) that reads your GPS speed, finds the speed limit of the road you are on,
and warns you **5 km/h before** you reach it, by text notification and by voice.

## Open and run

1. Install Android Studio (current stable), choose **Open**, and select this folder.
2. Let Gradle sync. Studio creates the Gradle wrapper and downloads dependencies.
   If it offers to update the Android Gradle Plugin, Kotlin or Compose versions, accept.
3. Run on a **real phone** (GPS, text-to-speech and Bluetooth routing do not work properly on emulators).
4. To try the alerts without driving: **Settings → Simulated drive**, then **Drive → Start monitoring**.

Unit tests: `./gradlew test` (or right-click `app/src/test` → Run).

## Build the APK on GitHub (no Android Studio needed)

1. Create a GitHub repository and upload everything in this folder, including the hidden `.github` folder
   and `gradlew` / `gradlew.bat`.
2. Open the repository's **Actions** tab. The *Build SpeedGuard APK* workflow runs on every push
   (or press **Run workflow**). It runs the unit tests, then builds the app.
3. When it finishes, open the run and download **SpeedGuard-debug-apk** from *Artifacts*. Unzip it and install
   `app-debug.apk` on your phone (allow "install unknown apps" for your browser or file manager).
4. If the run fails, open the failed step and copy the red error lines. The Android layer has never been compiled,
   so a first-build fix is likely.

The debug APK is signed with a throw-away debug key, which is fine for testing on your own phone.
A Play Store release needs your own signing key, which should never be committed to the repository.

## Status – read this first

| Part | State |
|---|---|
| Alert engine, GPS filter, road matcher, limit tracker, trip stats, simulated drive (`core/`) | Pure Kotlin. **45 unit tests pass**, including the scripted drive run end-to-end through the whole pipeline. |
| Android layer (service, GPS, TTS, notifications, Compose UI, storage) | Written carefully against the Android APIs but **not compiled or run on a device** in the environment I built it in. Expect to fix a few small compile or lint issues on first sync, and test on a phone before trusting it. |
| Road speed-limit lookup | Works against OpenStreetMap data. **Coverage in the UAE is not verified** – see below. |

## Where the speed limits come from (important)

Default provider: OpenStreetMap through the public Overpass API (`location/Overpass.kt`). It is free and needs no key,
but:

* Limits exist only where mappers tagged them. Some UAE roads (slip roads, new roads, local streets) will have no tag.
  The app then shows **"No speed limit data for this road"** and stays silent. It never guesses.
* Real UAE limits can also change by signage or camera zones that are not in map data.
* The public Overpass servers have a fair-use policy. Fine for testing and personal use; for a published app, run your
  own Overpass instance or use a commercial provider.

To use a commercial provider (HERE, TomTom, Mapbox, …), replace `OverpassClient.fetchRoads` so it returns a list of
`RoadWay` (geometry + limits). Nothing else depends on the data source.

## How alerts work

Threshold = limit − margin (default 5 km/h), recalculated for every road.

| Limit | Level 1 – approaching | Level 2 – reached | Level 3 – exceeded |
|---|---|---|---|
| 40 | 35 | 40 | 41+ |
| 60 | 55 | 60 | 61+ |
| 80 | 75 | 80 | 81+ |
| 100 | 95 | 100 | 101+ |
| 120 | 115 | 120 | 121+ |

* Decisions use the speed **rounded to whole km/h**, the same number on screen.
* A level must hold for **two consecutive GPS fixes (~1 s)** before it is announced, so an alert normally fires
  within 1–2 km/h of the crossing, not on the exact first fix. Lower `AlertConfig.confirmMs` / `minConfirmSamples`
  if you prefer speed over noise immunity.
* The dashboard colour is instant (green / yellow / red); only the announcement waits for confirmation.
* Level 1 is announced once. Levels 2–3 repeat on your chosen interval (Once / 15 / 30 / 60 s), plus an early repeat if
  your speed climbs 10 km/h past the last announced speed.
* Alerts re-arm when speed falls 1 km/h below the threshold (hysteresis stops flapping at the boundary).
* A new road/limit resets the state, so entering a slower road at speed alerts immediately.
* Bad GPS is handled in `SpeedFilter`: fixes with poor accuracy are rejected, one-sample spikes are replaced by the
  median of the last three, and 5 s without a good fix shows "GPS lost" and pauses alerts.
* Limits are stabilised in `SpeedLimitTracker`: a new limit needs two consistent readings; three "no limit here"
  readings clear it; if lookups fail the last confirmed limit is kept, flagged, for at most 20 s.

## Permissions and background behaviour

* Precise location (required), notifications (Android 13+), foreground-service location type.
* **Background location is deliberately not requested.** A foreground service started while the app is on screen can
  keep using location with the screen locked or another app open, and avoiding the permission avoids a much stricter
  Google Play review. Monitoring therefore always starts from the app (or "Start when the app opens").
* Persistent notification shows while monitoring, with a Stop button.
* Some phone makers (Xiaomi, Huawei, Samsung…) kill background apps aggressively. The app prompts for the
  battery-optimisation exemption; also check dontkillmyapp.com for your phone.
* Voice uses the "navigation guidance" audio usage and requests ducking audio focus, so it is routed to Bluetooth car
  audio the way navigation apps are. Behaviour varies by car.

## Project layout

```
app/src/main/java/com/speedguard/
  core/      pure Kotlin: AlertEngine, SpeedFilter, RoadMatcher, SpeedLimitTracker, SpeedGuardCore,
             AlertTexts (add languages here), SimulatedDrive, Trips
  location/  GPS source (LocationManager + GNSS status), simulated source, Overpass client + cache
  service/   MonitoringService (foreground), MonitorSession (pipeline wiring), VoiceAnnouncer, AlertNotifier
  data/      Settings (DataStore), TripRepository (local JSON)
  ui/        Compose: Dashboard (gauge), Trips, Settings, first-run Gate, Theme
app/src/test/java/com/speedguard/core/   unit tests
```

## Add another voice language

Implement `AlertTexts` (title, body, voice sentence) in `core/AlertTexts.kt`, register it in `AlertTextsRegistry`,
and add the language tag to `voiceLanguages` in `ui/SettingsScreen.kt`. The device needs that language's TTS voice
installed; otherwise the app falls back to English.

## Before publishing

* Raise `compileSdk` / `targetSdk` to what Google Play currently requires and re-test.
* Replace the Overpass `User-Agent` in `OverpassClient` with your app name and a contact address.
* Provide a privacy policy: location is used on-device; approximate position is sent to the road-data server.
* Credit: "© OpenStreetMap contributors" (already in Settings → About).
* Test in a car (passenger operating the phone) on roads with known limits before relying on it.
