# NOVA V3 — AI robot companion & Android phone assistant

Kotlin · Jetpack Compose · Material 3 · MVVM · Coroutines/StateFlow · Room · DataStore · Android Keystore · OkHttp WebSocket.

## Build
1. Push this folder to a GitHub repository.
2. Actions → "Android CI" runs tests and builds the debug APK (artifact `nova-debug-apk`). It also runs on every push.
3. Signed release: add secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`, then run the workflow manually with `build_release`.
4. Local: `gradle wrapper` once (the wrapper JAR is not included), then `./gradlew assembleDebug`. Needs JDK 17 + Android SDK 35.

## Features
Animated Canvas face (14 states) · status line · mic indicator · wake word "سلام نوا"/"Hey NOVA" (fuzzy, sensitivity) · multi-step voice dialogue (fa/en) ·
SMS / call / alarm / reminder / open app / time · custom voice commands (Room) · confirmation for SMS and calls · optional online AI (OpenAI-compatible) ·
Phone Assistant screen · settings · robot simulator + disabled-by-default WebSocket link.

## Known limits (read docs/TESTING_STATUS.md)
- Wake word uses Android SpeechRecognizer (offline model preferred if installed). It is not a dedicated keyword-spotting model; the recognizer service may use the network depending on the device. `WakeWordEngine` is isolated so Vosk/Porcupine can replace it.
- Android restricts mic use in background/locked states and launching apps/calls from the background; NOVA never claims to listen when Android forbids it.
- API keys are never in the repo; the key you enter is stored encrypted on the device.
