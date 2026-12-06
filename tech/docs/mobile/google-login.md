# Google Login (iOS & Android)

## 1. Overview

This document describes how to integrate Google Sign-In into a React Native application on both iOS and Android using:

- Package: `@react-native-google-signin/google-signin`
- Version: `13.3.1`
- OAuth 2.0 credentials from Google Cloud Console
- ID Token authentication with backend

Google Sign-In is implemented natively on each platform. The JavaScript API is shared, but the OAuth configuration differs between iOS and Android.

## 2. OAuth Client IDs

Before implementing the integration, create the required OAuth credentials in Google Cloud Console.

Google uses different OAuth Client ID types for different platforms.

### 2.1. Client ID comparison

| Client ID | Platform | Purpose |
|---|---|---|
| Web Client ID | Backend / Shared | Identifies the backend audience and is used to obtain the ID Token |
| iOS Client ID | iOS | Identifies the iOS application through its Bundle ID |
| Android Client ID | Android | Identifies the Android application through Package Name and SHA-1 |

**Important:**

- Web Client ID is shared between iOS and Android.
- iOS Client ID is specific to iOS.
- Android Client ID is specific to Android.
- Android Client ID is registered in Google Cloud but is not passed to `GoogleSignin.configure()`.
- The Web Client ID must be used when the application needs an ID Token for backend authentication.

### 2.2. Recommended configuration

For one application supporting both platforms:

```text
Google Cloud Project
│
├── Web OAuth Client
│   └── WEB_CLIENT_ID
│
├── iOS OAuth Client
│   ├── IOS_CLIENT_ID
│   ├── Bundle ID
│   └── Reversed Client ID
│
└── Android OAuth Client
    ├── Package Name
    └── SHA-1 Fingerprint
```

You normally need:

- 1 Web OAuth Client
- 1 iOS OAuth Client
- 1 or more Android OAuth Clients, depending on signing configurations

### 2.3. Create OAuth credentials

Open [Google Cloud Console](https://console.cloud.google.com/).

Navigate to:

`Google Auth Platform → Clients`

Create the following credentials.

#### A. Web OAuth Client

1. Select Create Client.
2. Application type: Web application.
3. Enter a descriptive name.
4. Create the client.
5. Copy the Client ID.

Example:

```env
GOOGLE_WEB_CLIENT_ID=123456789-abcdef.apps.googleusercontent.com
```

This ID is used in React Native configuration and backend token verification.

#### B. iOS OAuth Client

1. Select Create Client.
2. Application type: iOS.
3. Enter the application's Bundle ID.
4. Create the client.
5. Copy the Client ID.

Example:

```env
GOOGLE_IOS_CLIENT_ID=123456789-xyz.apps.googleusercontent.com
```

Also obtain the iOS URL Scheme, which is the reversed Client ID.

Example:

```text
com.googleusercontent.apps.123456789-xyz
```

The URL Scheme is required for Google Sign-In to return to the application after authentication.

#### C. Android OAuth Client

1. Select Create Client.
2. Application type: Android.
3. Enter the application's Package Name.
4. Enter the SHA-1 certificate fingerprint.
5. Create the client.

Example:

```text
Package Name: com.example.app
SHA-1: AA:BB:CC:DD:...
```

You need to register every relevant signing certificate, including:

- Local debug keystore
- Local release keystore
- EAS Build keystore, if applicable
- Google Play App Signing certificate

The Android OAuth Client ID is used for application identification and configuration validation. It is not required as a JavaScript configuration parameter.

## 3. Android Configuration

### 3.1. Get SHA-1 fingerprint

For local Android builds:

```bash
cd android
./gradlew signingReport
```

Find the SHA-1 fingerprint for the relevant build variant.

For Google Play releases:

1. Open Google Play Console.
2. Select your application.
3. Navigate to App integrity / Play App Signing.
4. Find App signing key certificate.
5. Copy the SHA-1 fingerprint.

**Important:** The upload certificate and app signing certificate can be different. Google Play distributes an application signed with the app signing key.

Register both fingerprints when they are relevant to your distribution workflow.

### 3.2. Register SHA-1

Go back to Google Cloud Console.

Create an Android OAuth Client for each required combination of:

- Package Name
- SHA-1 fingerprint

For example:

```text
com.example.app + Debug SHA-1
com.example.app + Release SHA-1
com.example.app + Play App Signing SHA-1
```

The package name must exactly match the application's Android application ID.

### 3.3. Build and verify

No additional JavaScript configuration for Android Client ID is necessary.

The native library uses the Android application configuration and Google Play Services.

If authentication returns `DEVELOPER_ERROR` or error code `10`, check:

- Package Name
- SHA-1 fingerprint
- Correct Google Cloud Project
- Correct Web Client ID

## 4. iOS Configuration

### 4.1. Configure URL Scheme

Google Sign-In requires a URL Scheme to return to the application after authentication.

Use the reversed iOS Client ID obtained from Google Cloud Console.

Example:

```text
iOS Client ID:

123456789-xyz.apps.googleusercontent.com

Reversed Client ID:

com.googleusercontent.apps.123456789-xyz
```

Add the reversed Client ID to the application's URL Types.

In Xcode:

1. Open the `.xcworkspace`.
2. Select the application target.
3. Open Info.
4. Find URL Types.
5. Add a URL Scheme.
6. Enter the reversed Client ID.

Example:

```text
com.googleusercontent.apps.123456789-xyz
```

Do not use the Web Client ID as the URL Scheme.

### 4.2. Configure iOS Client ID

There are two options:

**Option A – Explicit configuration**

Pass `iosClientId` directly to `GoogleSignin.configure()`.

**Option B – GoogleService-Info.plist**

If using Firebase, the library can obtain the iOS Client ID from `GoogleService-Info.plist`.

For projects without Firebase, explicit configuration is recommended.

## 5. Install Package

Install the package:

```bash
npm install @react-native-google-signin/google-signin@13.3.1
```

For iOS, install CocoaPods dependencies:

```bash
cd ios
pod install
```

Rebuild the native application after installation. A Metro reload alone is not sufficient for native module changes.

## 6. React Native Implementation

### 6.1. Environment Configuration

Keep the OAuth credentials in environment-specific configuration.

```env
GOOGLE_WEB_CLIENT_ID=your-web-client-id.apps.googleusercontent.com
GOOGLE_IOS_CLIENT_ID=your-ios-client-id.apps.googleusercontent.com
```

The Android Client ID does not need to be included in the JavaScript configuration.

### 6.2. Configure Google Sign-In

Configure Google Sign-In once during application initialization.

```typescript
import { GoogleSignin } from '@react-native-google-signin/google-signin';

GoogleSignin.configure({
  webClientId: GOOGLE_WEB_CLIENT_ID,
  iosClientId: GOOGLE_IOS_CLIENT_ID,
  offlineAccess: false,
});
```

Notes:

- `webClientId` must be the OAuth Client ID of type Web.
- `iosClientId` is only used on iOS.
- `offlineAccess: false` is sufficient when the application only needs an ID Token for authentication.
- Do not configure Google Sign-In every time the login screen renders.

### 6.3. Sign In

Example implementation:

```typescript
import {
  GoogleSignin,
  isSuccessResponse,
  statusCodes,
} from '@react-native-google-signin/google-signin';

export async function signInWithGoogle() {
  try {
    await GoogleSignin.hasPlayServices({
      showPlayServicesUpdateDialog: true,
    });

    const response = await GoogleSignin.signIn();

    if (!isSuccessResponse(response)) {
      return null;
    }

    const { idToken } = await GoogleSignin.getTokens();

    if (!idToken) {
      throw new Error('Google ID Token is missing');
    }

    return {
      idToken,
      user: response.data.user,
    };
  } catch (error) {
    if (error.code === statusCodes.SIGN_IN_CANCELLED) {
      return null;
    }

    if (error.code === statusCodes.IN_PROGRESS) {
      throw new Error('Google Sign-In is already in progress');
    }

    if (error.code === statusCodes.PLAY_SERVICES_NOT_AVAILABLE) {
      throw new Error('Google Play Services is unavailable');
    }

    throw error;
  }
}
```

The returned `idToken` should be sent to the backend for verification.

### 6.4. Backend Authentication

Send the ID Token to your backend:

```http
POST /auth/google
Content-Type: application/json
```

Request:

```json
{
  "idToken": "GOOGLE_ID_TOKEN"
}
```

Backend responsibilities:

1. Receive the Google ID Token.
2. Verify the token signature using Google's public keys.
3. Validate the token issuer.
4. Validate the audience (`aud`) against the expected Web Client ID.
5. Validate expiration.
6. Extract user information.
7. Find or create the corresponding application user.
8. Issue your application's own access token and refresh token.

Never trust user information returned directly from the mobile application without verifying the ID Token.

Google ID Token verification documentation:

https://developers.google.com/identity/gsi/web/guides/verify-google-id-token

### 6.5. Sign Out

```typescript
export async function signOutFromGoogle() {
  await GoogleSignin.signOut();
}
```

Call this when the user explicitly disconnects their Google account or when your logout flow requires clearing the Google Sign-In session.

Remember to clear your application's own authentication session separately.

## 7. Sign-In Flow

```text
React Native App
       |
       v
GoogleSignin.signIn()
       |
       v
Google Authentication
       |
       v
Google Account Selected
       |
       v
Get Google ID Token
       |
       v
POST /auth/google
       |
       v
Backend Verifies ID Token
       |
       v
Find / Create Application User
       |
       v
Issue Application Access Token
       |
       v
Authenticated
```

The same authentication flow is used on both iOS and Android.

Only the native OAuth configuration differs.

## 8. Troubleshooting

| Error / Issue | Possible Cause | Solution |
|---|---|---|
| `DEVELOPER_ERROR` | Incorrect Android OAuth configuration | Check Package Name and SHA-1 |
| Error code `10` | Android OAuth credentials mismatch | Verify SHA-1 and OAuth Client |
| Works in Debug but not Release | Missing release SHA-1 | Register release certificate |
| Works locally but not from Play Store | Missing Play App Signing SHA-1 | Register Play signing certificate |
| iOS app crashes after tapping Google Sign-In | Incorrect URL Scheme | Verify reversed iOS Client ID |
| Missing ID Token | Incorrect or missing Web Client ID | Check `webClientId` |
| Google Play Services unavailable | Device does not have supported Google Play Services | Check device compatibility |
| Login returns cancelled unexpectedly on iOS | Another modal is being presented | Avoid presenting Google Sign-In while another modal is active |

For additional configuration checks:

```bash
npx @react-native-google-signin/config-doctor
```

## 9. Final Checklist

### Google Cloud Console

- [ ] Create Web OAuth Client.
- [ ] Create iOS OAuth Client.
- [ ] Create Android OAuth Client.
- [ ] Register all required Android SHA-1 fingerprints.
- [ ] Verify iOS Bundle ID.
- [ ] Verify Android Package Name.

### iOS

- [ ] Configure reversed iOS Client ID as URL Scheme.
- [ ] Configure `iosClientId`.
- [ ] Run `pod install`.
- [ ] Rebuild the application.
- [ ] Test Google Sign-In on a physical device.

### Android

- [ ] Register Debug SHA-1.
- [ ] Register Release SHA-1.
- [ ] Register Play App Signing SHA-1.
- [ ] Verify Package Name.
- [ ] Rebuild the application.
- [ ] Test both Debug and Release builds.

### Backend

- [ ] Receive Google ID Token.
- [ ] Verify token signature.
- [ ] Validate issuer, audience and expiration.
- [ ] Create or retrieve application user.
- [ ] Issue application access and refresh tokens.

## 10. Official References

- React Native Google Sign-In: https://react-native-google-signin.github.io/docs/original
- Configuration Guide: https://react-native-google-signin.github.io/docs/setting-up/get-config-file
- Troubleshooting: https://react-native-google-signin.github.io/docs/troubleshooting
- Google OAuth Credentials: https://console.cloud.google.com/
- Google ID Token Verification: https://developers.google.com/identity/gsi/web/guides/verify-google-id-token

---

**Implementation Summary**

For a React Native application supporting both iOS and Android, the recommended configuration is:

- One shared Web Client ID.
- One iOS Client ID.
- Android OAuth Client(s) registered with the appropriate Package Name and SHA-1 fingerprints.
- One shared React Native implementation.
- Backend authentication using Google ID Token verification.

Firebase is not mandatory for this integration.