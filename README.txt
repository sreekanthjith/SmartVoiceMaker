Smart Voice Maker - Android Studio project (Kotlin)
-------------------------------------------------
What you get:
- A minimal Android app project with:
  * TTS using device TextToSpeech
  * Simple Unicode-based language detection (Malayalam, Tamil, English)
  * Play / Pause (stop) / Resume (replay) / Stop controls
  * Save TTS output to Downloads folder (Android Q+ via MediaStore)
  * Start/Stop microphone recording (saved to app files)
  * Runtime permission handling (microphone)

How to build:
1. Download and unzip the project.
2. Open in Android Studio (recommended 2022.3+ or newer).
3. Let Gradle sync. If plugin versions need adjustment, Android Studio will prompt.
4. Build -> Build Bundle(s) / APK(s) -> Build APK(s)
5. Install on device. For Android 11+ storage behavior, use built-in file picker or MediaStore paths.

Notes:
- This is a functional starter template. You should:
  * Add icons in res/mipmap
  * Improve UI/UX and error handling
  * Implement better pause/resume behavior if needed (TTS pause is not native)
  * Handle storage permissions per Android version
  * Add offline language-pack guidance for users (install TTS language data)
