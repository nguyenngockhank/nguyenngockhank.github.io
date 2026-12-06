# Android Build 

## 1. Overview

This document describes how to set up an Android development environment, configure a React Native project, and build an Android application.

It covers two scenarios:

- **New Project:** Initialize a new React Native application and prepare it for Android development.
- **Existing Project:** Configure the environment and build an existing React Native application.

Two build approaches are supported:

- **Local Build:** Build directly on a developer's machine.
- **Bitrise Build:** Build remotely using Bitrise CI/CD infrastructure.

## 2. Prerequisites

Required tools:

| Tool | Purpose |
|---|---|
| macOS / Windows / Linux | Development environment |
| Node.js | JavaScript runtime |
| npm | Package management |
| JDK | Java development and Android compilation |
| Android Studio | Android SDK and Emulator management |
| Android SDK | Android build tools and platform APIs |
| Gradle | Android build automation |
| Fastlane (Optional) | Build and distribution automation |

### 2.1. Install Android Studio

Download Android Studio:

https://developer.android.com/studio

Install the required SDK components through Android Studio SDK Manager:

- Android SDK Platform
- Android SDK Build-Tools
- Android SDK Command-line Tools
- Android Emulator
- Android Platform-Tools

### 2.2. Configure Environment Variables

For macOS / Linux, add the following to `~/.zshrc` or `~/.bashrc`:

```bash
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
```

Reload shell configuration:

```bash
source ~/.zshrc
```

Verify installation:

```bash
adb version
java -version
```

For Windows, configure `ANDROID_HOME` to the Android SDK installation directory and add `platform-tools` to the system PATH.

### 2.3. Java Development Kit (JDK)

Install the JDK version compatible with the project's Android Gradle Plugin and Gradle versions.

For many modern React Native projects, JDK 17 is a common baseline. Always verify the requirements of the project's Gradle configuration.

Verify:

```bash
java -version
```

## 3. New Project Setup

### 3.1. Create React Native Project

For Expo projects:

```bash
npx create-expo-app@latest my-app
cd my-app
```

For React Native CLI projects, follow the official React Native environment setup guide.

### 3.2. Configure Android

For Expo projects, configure Android in `app.json` or `app.config.js`.

Example:

```json
{
  "expo": {
    "name": "My App",
    "slug": "my-app",
    "android": {
      "package": "com.company.myapp",
      "versionCode": 1
    }
  }
}
```

Important configurations:

- `package`: Unique Android application identifier.
- `versionCode`: Integer build version used by Google Play.
- `versionName`: User-facing application version.
- `minSdkVersion`: Minimum supported Android API level.
- `targetSdkVersion`: Target Android API level.
- `compileSdkVersion`: Android API level used for compilation.
- Required permissions and native configurations.

### 3.3. Generate Native Android Project

For Expo projects:

```bash
npx expo prebuild --platform android
```

This generates the native `android/` directory.

For projects with an existing native Android directory, inspect the existing configuration before running Prebuild to avoid overwriting custom native changes.

## 4. Existing Project Setup

Clone the repository:

```bash
git clone <repository-url>
cd <project-directory>
```

Install JavaScript dependencies:

```bash
npm install
```

For Expo projects, generate the native Android project if required:

```bash
npx expo prebuild --platform android
```

Verify Android SDK and Java configuration:

```bash
java -version
adb version
```

Check connected devices:

```bash
adb devices
```

For projects that already contain an `android/` directory, inspect the Gradle configuration and existing native dependencies before making changes.

## 5. Android Configuration

Before building, verify the following configurations.

### 5.1. Application ID

The Application ID uniquely identifies the Android application.

Example:

```gradle
applicationId "com.company.myapp"
```

For Expo projects, this is configured through:

```json
{
  "expo": {
    "android": {
      "package": "com.company.myapp"
    }
  }
}
```

The Application ID must match the application registered in Google Play Console for existing applications.

### 5.2. SDK Versions

Verify the following Android SDK configurations:

| Configuration | Description |
|---|---|
| compileSdkVersion | SDK version used to compile the application |
| targetSdkVersion | Android API level the application targets |
| minSdkVersion | Minimum supported Android API level |

These values should be compatible with the React Native version, native dependencies, and Google Play requirements.

### 5.3. Version Configuration

Android uses two important version values:

```gradle
versionCode 1
versionName "1.0.0"
```

- `versionCode`: Integer used by Google Play to identify application updates. Must increase for each new release.
- `versionName`: Version displayed to users.

### 5.4. Build Variants

Android supports different build variants:

| Variant | Purpose |
|---|---|
| Debug | Development and debugging |
| Release | Production-ready build |

Projects may also define product flavors for different environments, such as development, staging, and production.

## 6. Build and Run

### 6.1. Run on Android Emulator

Start an Android Emulator through Android Studio or command line.

For Expo:

```bash
npx expo run:android
```

For React Native CLI:

```bash
npx react-native run-android
```

### 6.2. Build Debug APK

Using Gradle:

```bash
cd android
./gradlew assembleDebug
```

Output:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

Install the APK:

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

### 6.3. Build Release APK

```bash
cd android
./gradlew assembleRelease
```

Output:

```text
android/app/build/outputs/apk/release/app-release-unsigned.apk
```

A signed release APK requires the appropriate signing configuration.

### 6.4. Build Android App Bundle (AAB)

Google Play distribution generally uses Android App Bundle.

```bash
cd android
./grad