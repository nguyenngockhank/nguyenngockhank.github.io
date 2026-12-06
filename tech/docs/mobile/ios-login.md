# Apple Login

## 1. Overview

This document describes how to configure and integrate Sign in with Apple into a React Native iOS application using:

- `@invertase/react-native-apple-authentication`
- Apple Developer Portal
- iOS native authentication
- Backend identity token verification

Authentication flow:

```text
React Native App
      |
      v
Apple Authentication
      |
      v
Apple Identity Token
      |
      v
Backend API
      |
      v
Verify Apple Identity Token
      |
      v
Create / Find User
      |
      v
Issue Application Session
```

## 2. Apple Developer Portal Configuration

### Step 1: Enable Sign in with Apple

1. Open [Apple Developer - Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list).
2. Navigate to **Identifiers**.
3. Select the application's App ID.
4. Enable **Sign in with Apple** under Capabilities.
5. Save the configuration.

Repeat this configuration for each App ID that needs Apple Sign-In.

### Step 2: Provisioning Profile

After enabling the capability:

1. Regenerate the iOS provisioning profile if necessary.
2. Download the updated provisioning profile.
3. Update the profile in the build environment (e.g. Bitrise / Fastlane Match).
4. Ensure the profile includes the Sign in with Apple entitlement.

## 3. React Native Configuration

### Step 1: Install Package

```bash
npm install @invertase/react-native-apple-authentication
```

For iOS, install CocoaPods dependencies:

```bash
cd ios && pod install
```

### Step 2: Configure iOS Entitlements

If using Expo, configure the entitlement in `app.config.ts`:

```ts
ios: {
  entitlements: {
    'com.apple.developer.applesignin': ['Default'],
  },
},
```

If managing the native iOS project directly:

1. Open the project in Xcode.
2. Select the application target.
3. Navigate to **Signing & Capabilities**.
4. Add **Sign in with Apple**.

Ensure the generated `.entitlements` file contains:

```xml
<key>com.apple.developer.applesignin</key>
<array>
  <string>Default</string>
</array>
```

Avoid maintaining conflicting entitlement configurations between Expo and Xcode.

### Step 3: Rebuild the Application

Sign in with Apple requires native configuration. Rebuild the iOS application after changing entitlements.

A JavaScript OTA update is not sufficient.

## 4. Implementation

### Step 1: Import Dependencies

```ts
import {
  appleAuth,
  AppleButton,
} from '@invertase/react-native-apple-authentication';
```

### Step 2: Implement Sign-in

```ts
async function signInWithApple() {
  try {
    const credential = await appleAuth.performRequest({
      requestedOperation: appleAuth.Operation.LOGIN,
      requestedScopes: [
        appleAuth.Scope.FULL_NAME,
        appleAuth.Scope.EMAIL,
      ],
    });

    const {
      identityToken,
      authorizationCode,
      user,
      email,
      fullName,
    } = credential;

    if (!identityToken) {
      throw new Error('Apple identity token is missing');
    }

    const response = await api.auth.apple({
      identityToken,
      authorizationCode,
      user,
      email,
      fullName,
    });

    await saveSession(response);
  } catch (error: any) {
    if (error.code === appleAuth.Error.CANCELED) {
      return;
    }

    throw error;
  }
}
```

### Step 3: Render Apple Sign-in Button

```tsx
<AppleButton
  buttonStyle={AppleButton.Style.BLACK}
  buttonType={AppleButton.Type.SIGN_IN}
  style={{
    width: '100%',
    height: 48,
  }}
  onPress={signInWithApple}
/>
```

## 5. Backend Integration

The application should send the Apple Identity Token to the backend.

Example API:

```http
POST /auth/apple
Content-Type: application/json
```

Request:

```json
{
  "identityToken": "<APPLE_IDENTITY_TOKEN>",
  "authorizationCode": "<APPLE_AUTHORIZATION_CODE>",
  "user": "<APPLE_USER_ID>",
  "email": "user@example.com"
}
```

Backend responsibilities:

1. Verify the identity token signature using Apple's public keys.
2. Validate token claims:
   - `iss`: `https://appleid.apple.com`
   - `aud`: Application Bundle ID
   - `exp`: Token expiration
   - `nonce`: When nonce validation is implemented.
3. Extract the Apple `sub` claim as the provider user ID.
4. Find an existing account using the Apple provider ID.
5. Create a new account if no matching identity exists.
6. Issue the application's access token and refresh token.

**Important:** Never trust an identity token without server-side verification.

## 6. Important Considerations

- Apple may only return `email` and `fullName` during the first authorization. Store these values immediately.
- Users can choose **Hide My Email**, which provides an Apple Private Relay email address.
- Use Apple's `sub` claim as the stable provider identifier instead of email.
- Do not assume email is always available.
- Handle user cancellation separately from authentication failures.
- Consider account linking carefully when an existing account uses another login provider.

## 7. Build & Release Checklist

- [ ] Enable Sign in with Apple in Apple Developer Portal.
- [ ] Configure iOS entitlement.
- [ ] Update provisioning profile if necessary.
- [ ] Configure Bitrise / Fastlane signing assets.
- [ ] Install native dependencies.
- [ ] Rebuild iOS application.
- [ ] Implement Apple sign-in button.
- [ ] Implement Apple identity token verification on backend.
- [ ] Test first-time authorization.
- [ ] Test subsequent authorization.
- [ ] Test Hide My Email.
- [ ] Test user cancellation.
- [ ] Test account linking and account deletion flows.

## 8. Additional Resources

- [Apple Developer - Sign in with Apple](https://developer.apple.com/sign-in-with-apple/)
- [Apple Developer - Verifying a User](https://developer.apple.com/documentation/signinwithapplerestapi/verifying-a-user)
- [Invertase - React Native Apple Authentication](https://github.com/invertase/react-native-apple-authentication)