# Moonpetal — Anime Heart Companion

Standalone installable PWA prototype with an original anime companion portrait, local emotional settings, custom phrase reactions, offline fallback chat, optional OpenRouter-compatible chat endpoint, speech synthesis/recognition, and opt-in browser sensor listeners.

## Run locally

Serve this directory over HTTPS (or localhost), for example:

```bash
python -m http.server 8080
```

Open `http://localhost:8080`. Service workers and most device sensor APIs require HTTPS outside localhost.

## Android APK (GitHub Actions)

This repository includes `.github/workflows/android-apk.yml`. Push the source to GitHub, then open **Actions → Build Moonpetal Android APK → Run workflow**. GitHub's Ubuntu runner installs Java and the Android SDK, generates the Capacitor Android project, builds a debug APK, and uploads it as the `moonpetal-debug-apk` artifact. Download it from the completed workflow run.

The workflow builds a debug APK signed with the generated debug key. It is suitable for testing, not Play Store release. A release build requires your own signing key. Never commit signing keys or API keys.

## AI provider

The app works without a key using its local response engine. Optional online chat accepts an OpenAI-compatible chat-completions endpoint. OpenRouter is the default. The key is stored in browser local storage and sent from the browser to the configured provider. Do not use on shared devices; provider requests send conversation context to that provider.

## Sensor limitations

Web sensor APIs are browser/device dependent. Motion and orientation may require a user gesture and explicit permission. Ambient light and battery APIs are experimental or unavailable in many browsers. Proximity is a capability placeholder because modern browsers generally do not expose a standard proximity sensor API. Touch, visibility, network and available battery/voice events are handled when exposed.
