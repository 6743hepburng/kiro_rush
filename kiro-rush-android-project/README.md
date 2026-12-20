# Kiro Rush - Android build

The game lives in www/index.html. This project wraps it in an Android app with Capacitor.

## Option A: build in the cloud (no Android tools needed)
1. Create a new GitHub repository and upload everything in this folder (keep the .github folder).
2. Open the repository's Actions tab and run "Build APK" (it also runs on every push).
3. When it finishes, download the "kiro-rush-apk" artifact. Unzip it to get app-debug.apk.
4. Copy the APK to your phone and open it. Android will ask you to allow installs from that source.

## Option B: build on your computer
Needs Node 18+, JDK 17 and Android Studio (for the SDK).

    npm install
    npx cap add android
    # in android/app/src/main/AndroidManifest.xml add to the <activity> tag:
    #   android:screenOrientation="sensorLandscape"
    npx cap sync android
    cd android && ./gradlew assembleDebug

The APK is at android/app/build/outputs/apk/debug/app-debug.apk.

The debug APK is signed with a debug key, which is fine for installing on your own devices.
For the Play Store you would build a signed release bundle (Build > Generate Signed Bundle in Android Studio).
