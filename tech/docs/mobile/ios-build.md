# iOS Build 

## 1. Overview

This document describes how to set up an iOS development environment, configure a React Native project, and build an iOS application.

It covers two scenarios:

- **New Project:** Initialize a new React Native application and prepare it for iOS development.
- **Existing Project:** Configure the environment and build an existing React Native application.

## 2. Prerequisites

Required tools:

| Tool | Purpose |
|---|---|
| macOS | iOS development environment |
| Xcode | iOS SDK, Simulator, and native build tools |
| Xcode Command Line Tools | Build utilities |
| Node.js | JavaScript runtime |
| npm | Package management |
| Ruby | Fastlane runtime |
| CocoaPods | iOS native dependency management |
| Fastlane | Automate iOS build and signing |

Install Xcode from the Mac App Store.

Install Command Line Tools:

```bash
xcode-select --install
```

Verify Xcode installation:

```bash
xcodebuild -version
xcode-select -p
```

Install CocoaPods and Fastlane using the project's recommended Ruby environment.

```bash
gem install cocoapods
gem install fastlane
```

## 3. New Project Setup

### 3.1. Create React Native Project

Initialize the project using the framework and version selected for the application.

For Expo projects:

```bash
npx create-expo-app@latest my-app
cd my-app
```

For React Native CLI projects, follow the official React Native environment setup guide.

### 3.2. Configure iOS

For Expo projects, configure the iOS application in `app.json` or `app.config.js`.

Example:

```json
{
  "expo": {
    "name": "My App",
    "slug": "my-app",
    "ios": {
      "bundleIdentifier": "com.company.myapp",
      "buildNumber": "1"
    }
  }
}
```

Important configurations:

- `bundleIdentifier`: Unique application identifier registered with Apple.
- `buildNumber`: iOS build version.
- `deploymentTarget`: Minimum supported iOS version.
- App permissions and entitlements.
- Signing configuration.

### 3.3. Generate Native iOS Project

For Expo projects:

```bash
npx expo prebuild --platform ios
```

This generates the native `ios/` directory.

Install native dependencies:

```bash
cd ios
pod install
cd ..
```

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

For Expo projects, generate the native iOS project if required:

```bash
npx expo prebuild --platform ios
```

Install CocoaPods dependencies:

```bash
cd ios
pod install
cd ..
```

For projects that already contain an `ios/` directory, inspect the existing native configuration before running Prebuild. Avoid regenerating native files if the project maintains custom native changes.

## 5. iOS Configuration

Before building, verify the following configurations.

### 5.1. Bundle Identifier

The Bundle Identifier must match the application identifier registered in Apple Developer.

Example:

```text
com.company.myapp
```

### 5.2. Deployment Target

Set the minimum supported iOS version in the Xcode project or Podfile, according to the project's requirements and dependency compatibility.

### 5.3. Signing & Capabilities

Configure signing in Xcode:

- Select the correct Team.
- Configure Bundle Identifier.
- Enable Automatically manage signing for automatic signing, or configure manual signing.
- Enable required capabilities and entitlements.

### 5.4. Certificates and Provisioning Profiles

For device distribution, configure the appropriate Apple signing credentials:

- Apple Development Certificate: Development builds.
- Apple Distribution Certificate: App Store distribution.
- Development Provisioning Profile: Development device installation.
- App Store Provisioning Profile: App Store distribution.

## 6. Build and Run

### 6.1. Run on iOS Simulator

For Expo:

```bash
npx expo run:ios
```

For React Native CLI:

```bash
npx react-native run-ios
```

### 6.2. Open in Xcode

```bash
open ios/*.xcworkspace
```

Select the appropriate scheme and simulator/device, then click Run.

### 6.3. Build Release

Build an archive using Xcode:

1. Open the `.xcworkspace` file.
2. Select a generic iOS device or Any iOS Device.
3. Select Product → Archive.
4. Distribute the archive using the appropriate signing configuration.

## 7. Fastlane Build (Optional)

Fastlane can automate signing, building, and distribution.

Initialize Fastlane:

```bash
cd ios
fastlane init
```

Example `Fastfile`:

```ruby
default_platform(:ios)

platform :ios do
  desc "Build iOS application"
  lane :build do
    gym(
      scheme: "MyApp",
      configuration: "Release",
      export_method: "app-store"
    )
  end
end
```

Run:

```bash
cd ios
fastlane build
```

Signing must be configured before running a distribution build.

## 8. Troubleshooting

| Issue | Possible Solution |
|---|---|
| CocoaPods installation error | Check Ruby and CocoaPods versions |
| Pod install failure | Verify Podfile and deployment target compatibility |
| Signing error | Check Team, certificate, and provisioning profile |
| Bundle Identifier mismatch | Verify Xcode and Expo configuration |
| Xcode build failure | Clean build folder and inspect build logs |
| Missing native modules | Reinstall dependencies and run `pod install` |
| Simulator not found | Check Xcode installation and available simulators |

Useful commands:

```bash
# Clean Metro cache
npx expo start --clear

# Reinstall CocoaPods dependencies
cd ios
pod install --repo-update

# Clean Xcode build artifacts
rm -rf ~/Library/Developer/Xcode/DerivedData/*
```


## 9. Build Method Comparison

React Native iOS applications can be built using two approaches:

- **Local Build:** Build directly on a developer's Mac using Xcode, React Native CLI, Expo CLI, or Fastlane.
- **Bitrise Build:** Build remotely using Bitrise CI/CD infrastructure and automated workflows.

Both approaches use the same underlying iOS build tools, primarily Xcode and CocoaPods. The main difference is the build environment, automation, and artifact management.

### 9.1. Comparison

| Criteria | Local Build | Bitrise Build |
|---|---|---|
| Build environment | Developer's Mac | Bitrise macOS virtual machine |
| Xcode | Installed locally | Provided by selected Build Stack |
| Node.js | Installed locally | Configured in workflow |
| CocoaPods | Installed locally | Installed or executed in workflow |
| Dependency installation | Manual commands | Automated workflow steps |
| Code signing | Local Keychain and provisioning profiles | Bitrise Code Signing |
| Build execution | Developer initiated | Git trigger or manual workflow |
| Build configuration | Local environment and project settings | Workflow configuration and project settings |
| Caching | Local cache | CI cache |
| Build artifacts | Saved locally | Stored as Bitrise artifacts |
| TestFlight deployment | Fastlane or Transporter | Bitrise Deploy Step or Fastlane |
| Debugging | Direct access to Xcode and Simulator | Build logs and artifacts |
| Best suited for | Development and debugging | Automated builds and distribution |

### 9.2. Local Build Workflow

Local builds are suitable for development, native configuration changes, and troubleshooting.

Typical workflow:

```bash
# Install JavaScript dependencies
npm install

# Generate native iOS project (Expo projects only, if required)
npx expo prebuild --platform ios

# Install CocoaPods dependencies
cd ios
pod install
cd ..

# Run on iOS Simulator
npx expo run:ios

# Or open the Xcode workspace
open ios/*.xcworkspace
```

For release builds, use Xcode Archive or Fastlane.

**Advantages:**
- Direct access to Xcode, Simulator, and native debugging tools.
- Faster feedback during development.
- Full control over the local build environment.
- No dependency on CI build availability.

**Limitations:**
- Requires a properly configured Mac environment.
- Developers must manage Xcode, Ruby, CocoaPods, and signing credentials.
- Build results may differ between machines due to environment differences.

### 9.3. Bitrise Build Workflow

Bitrise provides a managed macOS build environment and automates the iOS build process.

Typical workflow:

```text
Git Repository
    |
    v
Bitrise Workflow Trigger
    |
    v
Clone Repository
    |
    v
Configure Build Environment
    |
    v
Install Dependencies
    |
    v
Generate Native Project (Expo only, if required)
    |
    v
Install CocoaPods
    |
    v
Run Tests (Optional)
    |
    v
Configure Code Signing
    |
    v
Xcode Archive & Export
    |
    v
Build Artifacts (IPA)
    |
    v
Deploy to TestFlight (Optional)
```

**Advantages:**
- Consistent and reproducible build environment.
- Automated builds triggered by Git events or manual execution.
- Centralized signing and build configuration.
- Build logs and artifacts available through the Bitrise dashboard.
- Supports automated TestFlight distribution.

**Limitations:**
- Requires Bitrise configuration and access to the project repository.
- Build execution depends on available CI resources and plan limits.
- Debugging native issues may require reproducing the problem locally.
- Signing credentials and environment variables must be configured securely.

### 9.4. Code Signing Differences

Both methods require valid Apple signing credentials for device distribution and App Store submission.

| Item | Local Build | Bitrise Build |
|---|---|---|
| Distribution Certificate | Imported into macOS Keychain | Uploaded to Bitrise or managed automatically |
| Certificate Password | Managed locally | Stored as a protected secret |
| Provisioning Profile | Installed locally or managed by Xcode | Uploaded or managed automatically |
| Apple Developer Account | Configured in Xcode | Connected through App Store Connect API or supported signing integration |
| Signing Execution | Xcode / Fastlane | Bitrise Workflow / Fastlane |

For manual signing, ensure the following values match:

- Bundle Identifier
- Apple Developer Team ID
- Distribution Certificate
- Provisioning Profile
- Required capabilities and entitlements

### 9.5. Fastlane vs. Bitrise

Fastlane and Bitrise serve different purposes and can be used together.

| Tool | Responsibility |
|---|---|
| Xcode | Compiles and archives the native iOS application |
| Fastlane | Automates signing, building, and distribution tasks |
| Bitrise | Provides CI infrastructure and orchestrates build workflows |

Bitrise does not replace Xcode or Fastlane. It can execute Fastlane lanes as part of its workflow or use native Bitrise Steps for building and deployment.

### 9.6. Recommended Usage

| Scenario | Recommended Method |
|---|---|
| Initial project setup | Local Build |
| Native module development | Local Build |
| Debugging iOS issues | Local Build |
| Testing build configuration | Local Build |
| Automated development builds | Bitrise Build |
| Release candidate builds | Bitrise Build |
| TestFlight distribution | Bitrise Build |
| Production release | Bitrise Build |

**Recommendation:**

Use Local Build as the primary development and troubleshooting method, and Bitrise as the standardized CI/CD build and distribution method.

Keep project-level configurations consistent between both environments, including:

- React Native / Expo version
- Node.js version
- Xcode version
- CocoaPods dependencies
- Bundle Identifier
- iOS Deployment Target
- Signing configuration

This ensures that an application that builds successfully locally can also be built consistently through Bitrise.

## References

- React Native Environment Setup: https://reactnative.dev/docs/set-up-your-environment
- Expo iOS Build: https://docs.expo.dev/build/setup/
- Expo Prebuild: https://docs.expo.dev/workflow/prebuild/
- Apple Developer: https://developer.apple.com/
- Xcode Documentation: https://developer.apple.com/documentation/xcode
- CocoaPods: https://cocoapods.org/
- Fastlane: https://docs.fastlane.tools/
