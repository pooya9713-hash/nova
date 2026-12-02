# Honest testing status

NOT verified in the environment that generated this project (no Android SDK, no network, no device):
- Gradle build / APK generation — first real build happens in GitHub Actions; expect to fix small compile errors.
- Face animations on a device, Persian speech recognition, Persian TTS voice availability, wake word accuracy.
- Foreground service behaviour with screen off / locked phone, battery usage.
- Direct SMS sending, calls, alarms, opening apps from the background.
- WebSocket link to a real ESP32.

Covered by JUnit tests (written, not yet executed): intent parsing, validator, wake-phrase fuzzy match, text normalisation,
robot protocol encode/decode, simulator limits.
