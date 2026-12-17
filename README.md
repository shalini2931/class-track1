# ClassTrack APK

## Option A: build in the cloud (no Android Studio needed)
1. Create a new GitHub repository and upload everything in this folder (keep the .github folder).
2. Open the Actions tab, run "Build APK" (it also runs on every push).
3. When it finishes, download the ClassTrack-APK artifact. Unzip it to get app-debug.apk and install it on your phone.

## Option B: build on your computer
Requires Node 20+, JDK 17 and Android Studio.
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android      # then Build > Build APK(s)
