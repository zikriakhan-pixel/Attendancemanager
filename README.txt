ATTENDANCE MANAGEMENT ANDROID PROJECT
Source: index(3).html (original uploaded file; copied unchanged into app/src/main/assets/index.html)

Build APK:
1. Install Android Studio on a Windows PC.
2. Open this folder (AttendanceManagerAndroid) in Android Studio.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK output: app/build/outputs/apk/debug/app-debug.apk

Features in this wrapper:
- Runs the original HTML app locally/offline inside Android WebView.
- Enables JavaScript, DOM storage and IndexedDB for the app's local records.
- Native file picker for Restore backup.
- Saves generated backup JSON and CSV into the device Downloads folder.
- Uses Android print service for Print report.

IMPORTANT:
- The APK has not been compiled in this environment because Android SDK and Gradle are not installed here.
- First build requires Android Studio with Android SDK 35 and internet access for Gradle dependencies.
- App data is stored locally inside this app's WebView storage and is separate from Chrome/browser data.
- Uninstalling the APK may erase its local app data. Export backups regularly.
