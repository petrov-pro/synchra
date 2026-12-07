---
title: Synchra — Privacy Policy
permalink: /privacy
---

# Synchra — Privacy Policy

_Last updated: December 7, 2026_

Synchra is a live speech translation app for Android, made by an individual developer
(GitHub: [petrov-pro](https://github.com/petrov-pro)). This policy explains what the app does
with your data. In short: the developer runs no servers and collects nothing about your
conversations. What leaves the phone goes only to the services you choose, listed below.

## Microphone

Synchra records audio from the microphone only while you have a session running (a
notification is shown the whole time). Audio is not saved to files.

## Free mode

Speech recognition and translation run entirely on the phone. Audio, transcripts and
translations do not leave the device.

To work offline, the app downloads:

- the speech recognition model from GitHub
  (`github.com/k2-fsa/sherpa-onnx`), and
- translation models through Google ML Kit.

Google ML Kit may send Google technical, non-personal information (device model, Android
version, app version, performance and error metrics) to operate and improve the service. It does
not send the text being translated. See
[ML Kit terms and privacy](https://developers.google.com/ml-kit/terms).

## Paid mode

Paid mode uses your own API keys:

- **Soniox** ([privacy policy](https://soniox.com/privacy)) receives the audio stream, the
  chosen languages and the context notes you typed, and returns the transcript and translation.
- **Anthropic** ([privacy policy](https://www.anthropic.com/legal/privacy)) receives the
  transcript of a conversation only when you ask for a summary.

These services process the data under your own account with them and their own policies.

## Data stored on the phone

Conversation history, summaries, settings and API keys are stored only on your device. API keys
are encrypted. App data is excluded from Android cloud backup. Deleting a conversation in the app
or uninstalling the app removes this data.

## Crash reports

Crash reports are **off until you turn them on** in Settings. When enabled, if the app crashes,
an anonymous report is sent through Google Firebase Crashlytics
([privacy](https://firebase.google.com/support/privacy)): device model, Android version, app
version, the crash stack trace and the app's last steps (for example "session started").
Conversations, contexts, summaries and API keys are never included. You can turn this off at
any time.

## What the developer does not do

- No accounts, no ads, no analytics, no tracking.
- No data is sold or shared with anyone for any purpose other than those listed above.

## Children

Synchra is not directed at children under 13.

## Changes

Changes to this policy are published on this page with a new date.

## Contact

Questions or requests: open an issue at
[github.com/petrov-pro/synchra/issues](https://github.com/petrov-pro/synchra/issues).
