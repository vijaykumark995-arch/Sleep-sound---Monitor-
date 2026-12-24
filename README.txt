SLEEP SOUND MONITOR — PWA PACKAGE

This is a basic, experimental web-app prototype. It is not a clinically validated snoring detector and cannot diagnose sleep apnea.

INSTALLATION:
1. These files must be hosted on an HTTPS website. A local ZIP/file opened in Safari is NOT enough for reliable Add to Home Screen installation, microphone access, or offline service worker support.
2. Once hosted, open the HTTPS URL in Safari on the iPhone.
3. Tap Share > Add to Home Screen > Add.
4. Open the Home Screen icon, tap Start monitoring, and grant microphone permission.
5. Keep the app foregrounded and screen awake while monitoring. iOS can suspend web apps and microphone capture when locked/backgrounded. This prototype cannot automatically start at bedtime or reliably monitor all night in the background.

PRIVACY:
- No audio files are created or uploaded.
- Audio samples are processed in memory and discarded.
- Only numerical session summaries are saved in local browser storage.
- No analytics or third-party network calls are included.
- Deleting website data / uninstalling may remove locally stored statistics.

LIMITATIONS:
- Event count is a crude RMS/zero-crossing heuristic; it may miss snoring or count other sounds.
- Quiet-gap estimates are not breathing pauses or apnea diagnoses.
- Input level is relative dBFS, not calibrated sound pressure level (dB SPL).
- No AirPods-specific microphone selection is implemented. The browser/iOS chooses the microphone route.
- For proper assessment of suspected sleep apnea, seek a clinician and validated sleep testing.

This package is source code, not a native iOS app, IPA, TestFlight build, or hosted website.
