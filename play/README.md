# Publishing Synchra on Google Play

Everything the Play Console asks for, prepared in this folder. Steps that need the Console itself
(or the Firebase console) are marked **manual**.

## 1. Build

```sh
./gradlew bundleRelease   # → app/build/outputs/bundle/release/app-release.aab
```

The bundle is signed with the **upload key** configured in `local.properties` (never committed):

```properties
synchra.keystore=/home/<you>/.android-keys/synchra-upload.jks
synchra.keystorePassword=...
synchra.keyAlias=upload
synchra.keyPassword=...
```

Keep a backup of the `.jks` file and the password somewhere safe (a password manager). With
Play App Signing, Google holds the app signing key; a lost upload key can be reset through Play
support, but that takes days.

Each upload needs a higher `versionCode` in `app/build.gradle.kts`.

## 2. Crash reports (Firebase Crashlytics) — manual, once

1. [Firebase console](https://console.firebase.google.com) → **Add project** (e.g. "Synchra"),
   Google Analytics not needed.
2. **Add app → Android**, package name `com.petroff.synchra`.
3. Download `google-services.json` into `app/` (it is git-ignored).
4. Rebuild: the Google Services and Crashlytics plugins switch on by themselves, and R8's mapping
   file is uploaded so stack traces are readable.

Reports are sent only after the user turns on **Settings → Send crash reports**.

## 3. Play Console — create the app (manual)

**Create app**: name `Synchra: Live Translation`, default language English (United States),
App, Free.

### Store listing (Grow → Store presence → Main store listing)

| Field | File |
|---|---|
| App name | `listing/en-US/title.txt` |
| Short description | `listing/en-US/short-description.txt` |
| Full description | `listing/en-US/full-description.txt` |
| App icon (512×512) | `icon-512.png` |
| Feature graphic (1024×500) | `feature-graphic.png` |
| Phone screenshots | `screenshots/phone/*.png` |

Category: **Productivity**. Contact email: required by Play, shown publicly. Website:
`https://github.com/petrov-pro/synchra`.

### App content (Policy → App content)

- **Privacy policy:** `https://petrov-pro.github.io/synchra/privacy` (source: `docs/privacy.md`,
  served by GitHub Pages from `main:/docs`).
- **Ads:** No ads.
- **App access:** All functionality is available without special access? → **No, some is
  restricted**: Paid mode needs the user's own Soniox / Anthropic API keys. Instructions for
  reviewers: "Free mode works without any login or key: open Settings, pick Free, tap Download
  for the speech model, choose languages, press Start. Paid mode requires the user's own Soniox
  API key, which we cannot share."
- **Content rating:** questionnaire, category *Utility, Productivity, Communication, or Other*;
  answer No to everything (no violence, user-to-user communication, sharing location, purchases,
  gambling). User-generated content: No.
- **Target audience:** 18+ (avoids the Families policy; nothing child-directed).
- **News app:** No. **Government app:** No. **Financial features:** none. **Health:** none.
- **Data safety:** see below.
- **Foreground service permissions:** see below.

### Data safety answers

- Does your app collect or share any of the required user data types? **Yes**
- Is all user data encrypted in transit? **Yes** (HTTPS / WSS)
- Do you provide a way for users to request data deletion? **Yes** — all data is on the device;
  deleting conversations or uninstalling removes it. (Crash reports: anonymous, no account.)

| Data type | Collected | Shared | Optional | Purpose | Notes |
|---|---|---|---|---|---|
| Audio → Voice or sound recordings | Yes | No* | Yes (Paid mode only) | App functionality | Streamed to Soniox under the user's own key, not stored by the app |
| App activity → Other user-generated content | Yes | No* | Yes | App functionality | Context notes to Soniox; transcript to Anthropic for summaries |
| App info and performance → Crash logs | Yes | No | Yes (opt-in) | Analytics | Firebase Crashlytics |
| App info and performance → Diagnostics | Yes | No | Yes (opt-in) | Analytics | Firebase Crashlytics, Google ML Kit |
| Device or other IDs | Yes | No | Yes (opt-in) | Analytics | Crashlytics installation ID |

\* Sending data to a service provider that processes it on the user's behalf (Soniox, Anthropic
with the user's own keys; Google Firebase) does not count as "sharing" in Play's definition.
Processed ephemerally: Audio — **Yes**.

### Foreground service declarations

The manifest declares two foreground service types; the Console asks for each, with a short
video (YouTube unlisted link) showing the feature:

- **Microphone** (`RecordingService`): "Live transcription and translation keep listening while
  the screen is off or another app is open, so a user can follow a meeting or lecture. The
  session is started by the user with Start and shows a notification until stopped." Video: start
  a session, lock the screen / switch app, show the notification and the text still coming.
- **Data sync** (WorkManager `SystemForegroundService`): "The one-time download of the ~650 MB
  on-device speech model for Free mode, started by the user with Download, with a progress
  notification." Video: tap Download, show the progress notification.

## 4. Release (manual)

- Upload `app-release.aab` to **Testing → Internal testing** first, install from the Play link
  on a phone and check Free and Paid modes.
- **Production:** a personal developer account created after November 13, 2023 must first run a
  **closed test with at least 12 testers for 14 days** before it can apply for production access.
  Older accounts can promote the release straight to production.
- Release notes (en-US): `Synchra 1.0.0 — first public release.`
