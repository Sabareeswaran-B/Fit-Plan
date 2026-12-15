# FitPlan AI (Android app)

HTML/JS app wrapped with Capacitor.

## Get the APK (no installs needed)
1. Create a new GitHub repo and upload this whole folder (keep the `.github` folder).
2. Open the repo > Actions > "Build APK" > Run workflow (it also runs on every push).
3. When it finishes, download the `FitPlanAI-apk` artifact, unzip, copy `app-debug.apk` to your phone and install it (allow "install unknown apps").

## Build locally
Needs Node 18+, JDK 17, Android Studio/SDK.
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk
(or `npx cap open android` and use Build > Build APK in Android Studio)

## API key
The app calls Google Gemini directly (model `gemini-flash-latest`). On first launch open Settings and
paste your Gemini key (free at https://aistudio.google.com/apikey). It is stored only on the device.
Do not hard-code the key in the source: anyone who gets the APK could extract it.
