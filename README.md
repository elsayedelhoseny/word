# Trujena Template — App Renaming & Bundle ID Migration Guide

A practical, copy‑paste friendly checklist to rename the app, change bundle IDs, swap icons, and update config across iOS & Android.

> **Important naming rules**
>
> - **App display name** (what users see on the launcher) can have spaces/case (e.g., `New App Name`).
> - **Package/bundle IDs** must be reverse‑DNS, all lowercase (e.g., `com.trujena.newapplicationid`).
> - **pubspec `name`** must be lowercase, no spaces, letters/digits/underscores only (e.g., `newappname`).

---

## 0) Project Metadata (pubspec.yaml)

**File:** `pubspec.yaml`

- Change the package name used by Dart/Flutter tooling:

```yaml
name: newappname  # was: olivia
```

> After editing, run:
>
> ```bash
> flutter clean && flutter pub get
> ```

---

## ✅ changes for ios_customization_paths

### 🔧 App Name

1. **File:** `ios/Runner/Info.plist`  
   **Line:** ~10–15  
   **Description:** Change the string value under `CFBundleDisplayName` to update the app launcher name.

   **Example:**
   ```xml
   <dict>
   <key>CFBundleDisplayName</key>
   <string>newAppName</string>
   </dict>
   ```

2. **File:** `ios/Runner/Info.plist`  
   **Line:** ~25–30  
   **Description:** Change the string value under `CFBundleName`.

   **Example:**
   ```xml
   <dict>
   <key>CFBundleName</key>
   <string>newAppName</string>
   </dict>
   ```

3. **File:** `ios/Runner/Info.plist`  
   **Line:** ~25–30  
   **Description:** Update the first word of each **UsageDescription** string so permission dialogs show the new app name.

   **Example:**
   ```xml
   <dict>
   <key>NSAppleMusicUsageDescription</key>
   <string>newAppName app does not access Apple Music data and does not require any additional permissions.</string>
   <key>NSCameraUsageDescription</key>
   <string>newAppName needs access to your Camera to enable you to take or choose and upload a new profile picture.</string>
   <key>NSLocalNetworkUsageDescription</key>
   <string>newAppName requires access to the local network</string>
   <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
   <string>newAppName app use your location to automatically detect your country for setting the country field in your profile.</string>
   <key>NSLocationWhenInUseUsageDescription</key>
   <string>newAppName need access to your location to deliver your orders to the correct address.</string>
   <key>NSMicrophoneUsageDescription</key>
   <string>newAppName app requires access to microphone when you will be used to record your speech at time of  press the "Mic" button.</string>
   <key>NSPhotoLibraryAddUsageDescription</key>
   <string>newAppName needs access to your photo library to enable you to choose and upload a new profile picture.</string>
   <key>NSPhotoLibraryUsageDescription</key>
   <string>newAppName needs access to your photo library to enable you to choose and upload a new profile picture.</string>
   </dict>
   ```

### 🎯 Package Name (iOS application ID)

> **Also update the real product bundle identifiers.** The Info.plist commonly uses `$(PRODUCT_BUNDLE_IDENTIFIER)`. Change it from Xcode or directly in `project.pbxproj` as shown below. Don’t forget the notification service extension target.

1. **File:** `ios/Runner/Info.plist`  
   **Line:** ~5–10  
   **Description:** Update `BGTaskSchedulerPermittedIdentifiers` to match the new application ID.

   **Current:**
   ```xml
   <dict>
   <key>BGTaskSchedulerPermittedIdentifiers</key>
   <array>
     <string>com.trujena.olivia</string>
   </array>
   </dict>
   ```

   **Target:**
   ```xml
   <dict>
   <key>BGTaskSchedulerPermittedIdentifiers</key>
   <array>
     <string>com.trujena.newapplicationid</string>
   </array>
   </dict>
   ```

2. **File:** `ios/Runner/Runner.entitlements`  
   **Line:** ~5–10  
   **Description:** Update application groups to the new ID.

   **Current:**
   ```xml
   <dict>
   <key>com.apple.security.application-groups</key>
   <array>
     <string>group.com.trujena.olivia.onesignal</string>
   </array>
   </dict>
   ```

   **Target:**
   ```xml
   <dict>
   <key>com.apple.security.application-groups</key>
   <array>
     <string>group.com.trujena.newapplicationid.onesignal</string>
   </array>
   </dict>
   ```

3. **File:** `ios/OneSignalNotificationServiceExtension/OneSignalNotificationServiceExtension.entitlements`  
   **Line:** ~4–10  
   **Description:** Update application groups to the new ID.

   **Current:**
   ```xml
   <dict>
   <key>com.apple.security.application-groups</key>
   <array>
     <string>group.com.trujena.olivia.onesignal</string>
   </array>
   </dict>
   ```

   **Target:**
   ```xml
   <dict>
   <key>com.apple.security.application-groups</key>
   <array>
     <string>group.com.trujena.newapplicationid.onesignal</string>
   </array>
   </dict>
   ```

4. **File (via Xcode UI):** `Runner` target → *General* → **Bundle Identifier**  
   **Description:** Set to `com.trujena.newapplicationid`.

5. **File (via Xcode UI):** `OneSignalNotificationServiceExtension` target → *General* → **Bundle Identifier**  
   **Description:** Set to `com.trujena.newapplicationid.OneSignalNotificationServiceExtension` (or similar suffix your project uses).

> After iOS changes:
>
> ```bash
> cd ios && pod install && cd ..
> ```

### 🧩 App Icons (Launcher icons)

- **Path:** `ios/Runner/Assets.xcassets/AppIcon.appiconset`
- **Action:** Replace the entire folder with your new icon set.

---

### ✅ iOS Summary

| Task        | File Path                                                                                    | Line   | What to Change                          |
|-------------|----------------------------------------------------------------------------------------------|--------|-----------------------------------------|
| App Name    | ios/Runner/Info.plist                                                                        | ~10–15 | `CFBundleDisplayName`                   |
| App Name    | ios/Runner/Info.plist                                                                        | ~25–30 | `CFBundleName`                          |
| Permissions | ios/Runner/Info.plist                                                                        | ~25–30 | UsageDescription strings (app name)     |
| Bundle ID   | **Xcode → Runner target**                                                                    | —      | **Bundle Identifier**                   |
| Bundle ID   | **Xcode → OneSignalNotificationServiceExtension target**                                     | —      | **Bundle Identifier**                   |
| BGTask IDs  | ios/Runner/Info.plist                                                                        | ~5–10  | `BGTaskSchedulerPermittedIdentifiers`   |
| App Group   | ios/Runner/Runner.entitlements                                                               | ~5–10  | `com.apple.security.application-groups` |
| App Group   | ios/OneSignalNotificationServiceExtension/OneSignalNotificationServiceExtension.entitlements | ~4–10  | `com.apple.security.application-groups` |
| App Icons   | ios/Runner/Assets.xcassets/AppIcon.appiconset                                                | N/A    | Replace icons with new ones             |

---

## ✅ changes for android_customization_paths

### 🔧 App Name

1. **File:** `android/app/src/main/AndroidManifest.xml`  
   **Line:** ~35–38  
   **Description:** Change the `android:label` attribute to update the launcher name.

   **Example:**
   ```xml
   <application
       android:label="newAppName"/>
   ```

### 🎯 Package Name (Android application ID)

1. **File:** `android/app/src/main/AndroidManifest.xml`  
   **Line:** ~40–43  
   **Description:** Update activity class path to match the new package.

   **Current:**
   ```xml
   <activity
       android:name="com.trujena.oliviaaa.MainActivity"/>
   ```

   **Target:**
   ```xml
   <activity
       android:name="com.trujena.newapplicationid.MainActivity"/>
   ```

2. **File:** `android/app/build.gradle`  
   **Line:** ~13–18  
   **Description:** Update Gradle namespace.

   **Current:**
   ```groovy
   android {
       // TODO: modify your app bundle id
       namespace 'com.trujena.oliviaaa'
   }
   ```

   **Target:**
   ```groovy
   android {
       // TODO: modify your app bundle id
       namespace 'com.trujena.newapplicationid'
   }
   ```

3. **File:** `android/app/build.gradle`  
   **Line:** ~30–35  
   **Description:** Update `defaultConfig.applicationId`.

   **Current:**
   ```groovy
   defaultConfig {
       // TODO: modify your app bundle id
       applicationId "com.trujena.oliviaaa"
   }
   ```

   **Target:**
   ```groovy
   defaultConfig {
       // TODO: modify your app bundle id
       applicationId "com.trujena.newapplicationid"
   }
   ```

4. **File:** `android/app/src/main/kotlin/com/trujena/oliviaa/MainActivity.kt`  
   **Line:** 1  
   **Description:** Change the package declaration and move the file into matching directories.

   **Current:**
   ```kotlin
   // package com.trujena.oliviaa
   ```

   **Target:**
   ```kotlin
   // package com.trujena.newapplicationid
   ```

   **Also rename folder path:**
   - From: `android/app/src/main/kotlin/com/trujena/oliviaa/`
   - To:   `android/app/src/main/kotlin/com/trujena/newapplicationid/`

> After Android changes:
>
> ```bash
> ./gradlew clean
> ```

### 🧩 App Icons (Launcher icons)

- **Path:** `android/app/src/main/res/`
- **Action:** Replace icon assets for all densities:
   - drawables: `drawable-*/`
   - mipmaps: `mipmap-*/`
- **Path:** `android/app/src/main/ic_launcher-playstore.png` → replace with new Play Store marketing icon using the same file name.

---

### ✅ Android Summary

| Task               | File Path                                             | Line     | What to Change                |
|--------------------|-------------------------------------------------------|----------|-------------------------------|
| App Name           | android/app/src/main/AndroidManifest.xml              | ~35–38   | `android:label`               |
| Package Name       | android/app/src/main/AndroidManifest.xml              | ~40–48   | Activity `android:name`       |
| Gradle Namespace   | android/app/build.gradle                              | ~13–18   | `namespace`                   |
| Application ID     | android/app/build.gradle                              | ~30–35   | `defaultConfig.applicationId` |
| Kotlin Package     | android/app/src/main/kotlin/.../MainActivity.kt       | 1        | `package` declaration         |
| Project Directory  | android/app/src/main/kotlin/.../                      | —        | directory path                |
| App Icons          | android/app/src/main/res/                             | N/A      | Replace image folders         |
| Play Store Icon    | android/app/src/main/ic_launcher-playstore.png        | N/A      | Replace main image file       |

---

## ✅ App Assets changes for new Trujena app

- **Path:** `assets/`
- **Action:** Add/replace icons:
   1. `ic_logo.png`
   2. `ic_navBar1.png`
   3. `ic_navBar2.png`
   4. `ic_navBar3.png`
   5. ...

> Ensure these are declared under `flutter/assets` in `pubspec.yaml` if they are new paths.

---

## ✅ changes for trujena dashboard app config

**File:** `/trujenaTemplate/lib/config_file.dart`

```dart
// TODO: add reviewerDateEnd for the app
final DateTime reviewerDateEnd = DateTime(2025, 10, 30);

// TODO: add your oneSignal APIKey  (Notification service app id from the admin panel)
final String oneSignalApiKey = 'REPLACE_ME';

// TODO: add otpMail that related to this store
final String otpMail = 'REPLACE_ME@trujena.com';

// TODO: add your dashboard account APIKey
final String dashboardApiKey = 'REPLACE_ME';

// TODO: add your dashboard default local model for the app
final Map<String, dynamic> dashboardLocalAppMainJson = { /* ... */ };
```

---

## 🔍 Verify there are no leftovers

Use these commands to find any old identifiers before committing:

```bash
# Adjust the patterns as needed (note: some projects used 'oliviaa'/'oliviaaa')
rg -n "olivia" . || true
rg -n "com\.trujena\.olivia" . || true
rg -n "com\.trujena\.oliviaa" . || true
rg -n "com\.trujena\.oliviaaa" . || true
```

> If `ripgrep (rg)` isn’t installed, use `grep -R "pattern" .` instead.

---

## 🧰 Build/clean after changes

```bash
flutter clean
flutter pub get
# iOS
cd ios && pod install && cd ..
# Android
./gradlew clean
```

---

## ⚡ Optional (time-savers)

- Consider using a renaming helper (only after committing a backup):
   - **Android Studio Refactor**: `Refactor > Rename` for package and directories.
   - Script the icon swap using your CI or a simple bash script that copies from `branding/<brand>/` into platform folders.

---

## 🧾 Top‑Level Summary

| Task              | File Path/Location                                   | What to Change / Value                             |
|-------------------|------------------------------------------------------|----------------------------------------------------|
| **pubspec name**  | `pubspec.yaml`                                       | `name: newappname` (was `olivia`)                  |
| iOS App Name      | `ios/Runner/Info.plist`                              | `CFBundleDisplayName`, `CFBundleName`              |
| iOS Permissions   | `ios/Runner/Info.plist`                              | UsageDescription strings with new name             |
| iOS Bundle ID     | Xcode → Runner target                                | Bundle Identifier = `com.trujena.newapplicationid` |
| iOS Extension ID  | Xcode → OneSignalNotificationServiceExtension target | Extension Bundle Identifier                        |
| iOS BGTask IDs    | `ios/Runner/Info.plist`                              | `BGTaskSchedulerPermittedIdentifiers`              |
| iOS App Groups    | `Runner.entitlements` + Extension entitlements       | `group.com.trujena.newapplicationid.onesignal`     |
| iOS Icons         | `Assets.xcassets/AppIcon.appiconset`                 | Replace with new icons                             |
| Android App Name  | `AndroidManifest.xml`                                | `android:label`                                    |
| Android Namespace | `android/app/build.gradle`                           | `namespace 'com.trujena.newapplicationid'`         |
| Android App ID    | `android/app/build.gradle`                           | `defaultConfig.applicationId`                      |
| Android Activity  | `AndroidManifest.xml`                                | `android:name` class path                          |
| Kotlin Package    | `MainActivity.kt` + folder path                      | `package com.trujena.newapplicationid`             |
| Android Icons     | `android/app/src/main/res/`                          | Replace drawable/mipmap sets                       |
| Assets            | `assets/`                                            | Replace/add icons                                  |
| Dashboard Config  | `/trujenaTemplate/lib/config_file.dart`              | Replace placeholders with real keys/values         |

---

### Done right = one clean commit
Once validated locally, commit with a clear message (e.g., `feat(branding): rename app to newAppName; update bundle IDs & icons`) and push. This keeps history clean for future brand swaps.
