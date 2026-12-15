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
The app calls OpenAI's Chat Completions API directly (default model `gpt-5.4-mini`).
Open Settings and paste your own OpenAI API key from https://platform.openai.com/api-keys.
Enable API billing on your OpenAI account; a ChatGPT subscription does not include API usage.
The optional Model field accepts an OpenAI model supporting Chat Completions and JSON mode.

The key is stored in this device's local storage, not encrypted storage. The key and profile
details (including any medical conditions or remarks) are sent to OpenAI when generating a plan.
Do not hard-code or distribute a shared key in the source or APK. For a publicly distributed
service using your own shared key, keep it on a backend instead.

When upgrading from Gemini, enter a new OpenAI key in Settings. Gemini credentials are not reused
or sent to OpenAI. Previously saved plans remain available in History.
