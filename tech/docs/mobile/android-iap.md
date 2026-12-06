# Android In-App Purchase Setup

**Package:** `expo-iap@5.3.1`  
**Platform:** Android  
**Payment framework:** Google Play Billing  
**Store management:** Google Play Console

## 1. Overview

Google Play Billing allows users to purchase digital products and subscriptions directly inside an Android application.

The integration consists of four main components:

| Component | Responsibility |
|---|---|
| Google Play Console | Product and subscription configuration |
| Google Play Billing | Native purchase integration |
| `expo-iap` | React Native purchase implementation |
| Backend API | Purchase verification and entitlement management |

### Purchase flow

```text
React Native App
      |
      v
   expo-iap
      |
      v
Google Play Billing
      |
      v
 Google Play Payment
      |
      v
 Purchase Token
      |
      v
 Backend Verification
      |
      v
 Google Play Developer API
      |
      v
 Update User Entitlement
      |
      v
 finishTransaction()
```

Google also sends Real-time Developer Notifications (RTDN) to the backend when purchase or subscription states change.

---

## 2. Google Play Console Setup

Open https://play.google.com/console/

### 2.1 Create Application

1. Open Google Play Console.
2. Select Create app.
3. Enter application information.
4. Configure the default language.
5. Select application type.
6. Complete the required declarations.

### 2.2 Configure Application ID

The Android application ID must match the package name registered in Google Play Console.

Example:

```json
{
  "expo": {
    "android": {
      "package": "com.example.myapp"
    }
  }
}
```

Important:

- Package name must match exactly.
- Package name cannot be changed after the app is published.
- Use the same package name for backend Google Play Developer API requests.

### 2.3 Configure App Signing

Navigate to:

```text
Play Console
  → Test and release
  → Setup
  → App signing
```

Google Play App Signing manages the application signing key used for distributed builds.

Understand the difference between:

- Upload key: Signs the AAB uploaded by the developer.
- App signing key: Signs APKs distributed to users by Google Play.

Keep the upload keystore and its credentials secure.

---

## 3. Create In-App Products

Navigate to:

```text
Play Console
  → Monetize with Play
  → Products
```

Google Play supports two main product categories:

| Product Type | Description | Example |
|---|---|---|
| One-time product | Purchased once or multiple times depending on configuration | Coins, points, premium unlock |
| Subscription | Recurring or prepaid access | Monthly / Yearly membership |

### 3.1 Create One-time Products

Navigate to:

```text
Monetize with Play
  → Products
  → One-time products
  → Create product
```

Configure:

- Product ID.
- Product name.
- Description.
- Product image if applicable.
- Pricing.
- Availability.

Example:

```text
com.example.coins.100
com.example.premium.unlock
```

Product IDs must be unique and cannot be changed or reused after creation.

### 3.2 Create Subscriptions

Navigate to:

```text
Monetize with Play
  → Products
  → Subscriptions
  → Create subscription
```

Configure:

- Product ID.
- Name.
- Description.
- Subscription settings.

Example:

```text
com.example.pro
```

### 3.3 Configure Base Plans

Unlike Apple, Google Play uses Base Plans and Offers to define subscription billing options.

Example:

| Subscription | Base Plan | Billing Period |
|---|---|---|
| `com.example.pro` | monthly | 1 Month |
| `com.example.pro` | yearly | 1 Year |

Each base plan must be activated before users can purchase it.

### 3.4 Configure Offers

Offers are optional and can provide promotional pricing.

Examples:

- Free trial.
- Introductory pricing.
- Discounted subscription.
- Promotional subscription period.

Configure eligibility and pricing phases as required.

### 3.5 Activate Products

Before testing:

- Activate one-time products.
- Activate subscription base plans.
- Configure regional availability.
- Configure pricing.
- Ensure the application is available through a testing track.

---

## 4. Google Play Developer API Setup

The backend needs access to Google Play Developer API to verify purchases.

### 4.1 Create Google Cloud Project

Open:

https://console.cloud.google.com/

1. Create or select a Google Cloud project.
2. Enable Google Play Android Developer API.
3. Open IAM & Admin.
4. Create a Service Account.

Example:

```text
iap-verification@my-project.iam.gserviceaccount.com
```

### 4.2 Create Service Account Key

1. Open the Service Account.
2. Navigate to Keys.
3. Select Add Key.
4. Select Create new key.
5. Choose JSON.
6. Download and securely store the key.

Never include this JSON file in the mobile application.

### 4.3 Grant Play Console Access

Open:

```text
Google Play Console
  → Users and permissions
  → Invite new users
```

Add the Service Account email.

Grant the minimum permissions required for purchase verification, including access to view financial data and order information as required by the Developer API.

Do not grant unnecessary administrative permissions.

### 4.4 Backend Verification

The backend uses the Google Play Developer API to verify the purchase token.

For one-time products:

```text
Purchases.products.get
```

For newer one-time product integrations:

```text
Purchases.productsv2.getproductpurchasev2
```

For subscriptions:

```text
Purchases.subscriptionsv2.get
```

Example subscription endpoint:

```text
GET https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/purchases/subscriptionsv2/tokens/{token}
```

Verify:

- Package name.
- Product ID.
- Purchase token.
- Purchase state.
- Expiration time.
- Acknowledgement state.
- Subscription status.

Only grant entitlements after successful verification.

---

## 5. React Native Integration

### 5.1 Install Package

```bash
npm install expo-iap@5.3.1
```

Verify installed version:

```bash
npm ls expo-iap
```

### 5.2 Configure Expo

Register the package in Expo configuration if using the config plugin:

```json
{
  "expo": {
    "plugins": [
      "expo-iap"
    ]
  }
}
```

Keep existing Expo configuration and plugins.

`expo-iap` automatically handles the required Android Billing dependencies and permissions.

### 5.3 Generate Native Project

IAP requires native modules and cannot run inside Expo Go.

Generate and build a custom development client:

```bash
npx expo prebuild
npx expo run:android
```

Or use EAS Build:

```bash
eas build --platform android --profile development
```

Rebuild the development client after changing native configuration.

---

## 6. Implement Purchase

### 6.1 Import APIs

```typescript
import {
  useIAP,
  ErrorCode,
  type Purchase,
} from 'expo-iap';
```

Main APIs:

| API | Responsibility |
|---|---|
| `useIAP()` | Manage Billing connection and purchase events |
| `fetchProducts()` | Fetch products and subscriptions |
| `requestPurchase()` | Start a purchase |
| `finishTransaction()` | Acknowledge or consume a purchase |
| `getAvailablePurchases()` | Retrieve available purchases |
| `restorePurchases()` | Restore previous purchases |

### 6.2 Define Product IDs

```typescript
export const PRODUCT_IDS = {
  premium: 'com.example.premium.unlock',
  coins100: 'com.example.coins.100',
  monthly: 'com.example.pro',
} as const;
```

### 6.3 Initialize IAP and Fetch Products

Use `useIAP` to manage the store connection and purchase listeners.

```typescript
import { useEffect } from 'react';
import { useIAP } from 'expo-iap';

const PRODUCT_IDS = [
  'com.example.premium.unlock',
  'com.example.coins.100',
  'com.example.pro',
];

export function useStore() {
  const {
    connected,
    products,
    subscriptions,
    fetchProducts,
    requestPurchase,
    finishTransaction,
    restorePurchases,
    availablePurchases,
  } = useIAP();

  useEffect(() => {
    if (!connected) return;

    fetchProducts({
      skus: PRODUCT_IDS,
      type: 'in-app',
    }).catch(console.error);

    fetchProducts({
      skus: ['com.example.pro'],
      type: 'subs',
    }).catch(console.error);
  }, [connected, fetchProducts]);

  return {
    connected,
    products,
    subscriptions,
    requestPurchase,
    finishTransaction,
    restorePurchases,
    availablePurchases,
  };
}
```

Product information includes:

- Product ID.
- Display name.
- Description.
- Localized price.
- Currency.
- Subscription offer information.

Always display the localized price returned by Google Play instead of hardcoding prices.

### 6.4 Implement One-time Purchase

```typescript
const purchaseProduct = async (productId: string) => {
  await requestPurchase({
    request: {
      google: {
        skus: [productId],
      },
    },
    type: 'in-app',
  });
};
```

### 6.5 Implement Subscription Purchase

```typescript
const purchaseSubscription = async (productId: string) => {
  await requestPurchase({
    request: {
      google: {
        skus: [productId],
      },
    },
    type: 'subs',
  });
};
```

For subscriptions with multiple base plans or offers, select the appropriate subscription offer returned by `fetchProducts()` and pass its offer token using the Android subscription offer configuration supported by the installed package.

Do not assume that a subscription product ID alone identifies the selected base plan.

### 6.6 Handle Purchase Result

Use `onPurchaseSuccess` and `onPurchaseError` to process purchase events.

```typescript
import {
  useIAP,
  ErrorCode,
  type Purchase,
} from 'expo-iap';

export function PurchaseManager() {
  const { finishTransaction } = useIAP({
    onPurchaseSuccess: async (purchase) => {
      try {
        const result = await api.verifyPurchase({
          platform: 'android',
          purchaseToken: purchase.purchaseToken,
          productId: purchase.productId,
        });

        if (!result.isValid) {
          throw new Error('Invalid purchase');
        }

        await refreshUserEntitlements();

        await finishTransaction({
          purchase,
          isConsumable: false,
        });
      } catch (error) {
        console.error('Purchase processing failed:', error);
      }
    },

    onPurchaseError: (error) => {
      if (error.code === ErrorCode.UserCancelled) {
        return;
      }

      if (error.code === ErrorCode.PurchaseInProgress) {
        return;
      }

      console.error('Purchase failed:', error);
    },
  });

  return null;
}
```

Mount the purchase manager at application level.

Important:

- `requestPurchase()` is event-based. Handle the final result through purchase callbacks.
- Verify purchase tokens on the backend.
- Grant entitlement only after successful verification.
- Call `finishTransaction()` after successful fulfillment.
- Do not finish a transaction when verification fails due to a temporary network or server error.
- Process purchases idempotently.

### 6.7 Consumable vs Non-consumable

Android requires different transaction completion behavior.

| Product Type | `isConsumable` | Behavior |
|---|---|---|
| Coins | `true` | Consume purchase so it can be purchased again |
| Premium unlock | `false` | Acknowledge purchase |
| Subscription | `false` | Acknowledge purchase |

Example:

```typescript
await finishTransaction({
  purchase,
  isConsumable: true,
});
```

For subscriptions and non-consumable products:

```typescript
await finishTransaction({
  purchase,
  isConsumable: false,
});
```

`finishTransaction()` handles the corresponding Android consumption or acknowledgement operation.

**Important:** Google Play requires purchases to be acknowledged within 3 days. Unacknowledged purchases may be automatically refunded.

---

## 7. Restore Purchases

Provide a Restore Purchases mechanism in the application.

Example:

```typescript
const restore = async () => {
  try {
    await restorePurchases();

    // Process available purchases.
    // Verify purchase tokens with the backend.
    // Refresh user entitlements.

  } catch (error) {
    console.error('Restore failed:', error);
  }
};
```

The backend must associate verified purchases with the currently authenticated user.

Do not assume that restoring purchases automatically grants access without verification.

For consumables, maintain the purchased balance in the backend because consumed products are not restored like subscriptions or permanent purchases.

---

## 8. Backend Integration

The backend is responsible for purchase verification and entitlement management.

### 8.1 Purchase Verification

Recommended flow:

```text
Mobile App
    |
    | Purchase Token
    v
Backend API
    |
    | Google Play Developer API
    v
Google Play
    |
    | Verified Purchase
    v
Backend Database
    |
    | Update Entitlement
    v
Return Purchase Status
```

Example API:

```text
POST /api/iap/android/verify
```

Request:

```json
{
  "productId": "com.example.pro",
  "purchaseToken": "GOOGLE_PURCHASE_TOKEN"
}
```

The authenticated user identity must come from the backend authentication context, not from an arbitrary user ID submitted by the client.

### 8.2 Database Structure

Suggested database entities:

```text
users
  id

iap_transactions
  id
  user_id
  platform
  product_id
  transaction_id
  purchase_token
  purchase_date
  expires_date
  status
  environment

user_entitlements
  id
  user_id
  entitlement
  expires_at
  status
```

Important:

- Use `purchaseToken` as a unique transaction reference.
- Prevent duplicate fulfillment.
- Store purchase status and expiration information.
- Never expose Service Account credentials to the mobile app.
- Support cross-platform entitlements if the same membership works on iOS and Android.

### 8.3 Real-time Developer Notifications (RTDN)

Google Play provides RTDN through Google Cloud Pub/Sub.

This allows the backend to receive subscription lifecycle events.

Setup:

1. Open Google Cloud Console.
2. Create or select a Cloud project.
3. Enable Cloud Pub/Sub.
4. Create a Pub/Sub topic.
5. Grant Google Play's notification service account Publisher access.
6. Create a push or pull subscription.
7. Configure the topic in Google Play Console.

Configure in:

```text
Play Console
  → Monetize with Play
  → Monetization setup
  → Real-time developer notifications
```

Example endpoint:

```text
POST /api/webhooks/google-play
```

Handle important events:

| Event | Action |
|---|---|
| SUBSCRIPTION_PURCHASED | Activate subscription |
| SUBSCRIPTION_RENEWED | Extend subscription |
| SUBSCRIPTION_CANCELED | Update renewal status |
| SUBSCRIPTION_IN_GRACE_PERIOD | Keep access according to grace period |
| SUBSCRIPTION_ON_HOLD | Handle suspended entitlement |
| SUBSCRIPTION_EXPIRED | Expire entitlement |
| SUBSCRIPTION_REVOKED | Revoke entitlement |
| ONE_TIME_PRODUCT_PURCHASED | Process one-time purchase |
| ONE_TIME_PRODUCT_CANCELED | Update purchase state |

After receiving an RTDN message:

1. Decode the Pub/Sub message.
2. Validate and deduplicate the notification.
3. Extract the purchase token.
4. Query Google Play Developer API for the latest purchase status.
5. Update the backend transaction and entitlement.
6. Acknowledge the Pub/Sub message after successful processing.

RTDN is an event notification, not a complete purchase verification response. Always query Google Play Developer API for the latest state.

---

## 9. Testing

### 9.1 Configure License Testing

Navigate to:

```text
Google Play Console
  → Settings
  → License testing
```

Add Gmail accounts for testers.

Configure the appropriate license response.

These accounts can make test purchases without being charged.

### 9.2 Create Internal Testing Track

Navigate to:

```text
Play Console
  → Test and release
  → Testing
  → Internal testing
```

Steps:

1. Create an internal testing release.
2. Upload a signed Android App Bundle (AAB).
3. Add tester email addresses or a Google Group.
4. Publish the testing release.
5. Share the opt-in URL.
6. Ask testers to install the application through Google Play.

### 9.3 Test on Physical Device

Use a real Android device with Google Play Store and Google Play Services.

Important:

- Sign in with the registered license tester account.
- Install the application through the Play Store testing link.
- Use the correct package name.
- Ensure products and base plans are active.

### 9.4 Test Scenarios

- Product list retrieval.
- Successful one-time purchase.
- Successful subscription purchase.
- User cancellation.
- Failed payment.
- Duplicate purchase.
- Pending purchase.
- Subscription renewal.
- Subscription cancellation.
- Subscription expiration.
- Grace period.
- Account hold.
- Restore purchases.
- Purchase verification.
- Transaction acknowledgement.
- Consumable purchase and repurchase.

Google Play provides test payment instruments for license testers, including successful and declined payment scenarios.

---

## 10. Production Checklist

### Google Play Configuration

- [ ] Application created.
- [ ] Package name configured.
- [ ] App signing configured.
- [ ] Developer account agreements completed.
- [ ] Payment profile and required financial information completed.
- [ ] One-time products created.
- [ ] Subscription products created.
- [ ] Base plans activated.
- [ ] Offers configured if required.
- [ ] Products available in target regions.

### Application

- [ ] `expo-iap@5.3.1` installed.
- [ ] Custom development build generated.
- [ ] Products fetched successfully.
- [ ] Purchase flow implemented.
- [ ] Purchase callbacks handled.
- [ ] Pending purchases handled.
- [ ] Backend verification integrated.
- [ ] `finishTransaction()` implemented.
- [ ] Consumable products consumed correctly.
- [ ] Restore Purchases implemented.

### Backend

- [ ] Google Cloud project configured.
- [ ] Google Play Android Developer API enabled.
- [ ] Service Account created.
- [ ] Service Account access granted in Play Console.
- [ ] Purchase token verification implemented.
- [ ] Transaction deduplication implemented.
- [ ] User entitlement management implemented.
- [ ] RTDN configured.
- [ ] Refund and expiration handling implemented.

### Release

- [ ] Internal testing completed.
- [ ] Purchase scenarios tested.
- [ ] Subscription lifecycle tested.
- [ ] Production backend credentials configured.
- [ ] Production purchase verification tested.
- [ ] Application submitted for review.

---




## 11. Official Documentation

### Expo IAP

- Expo IAP: https://github.com/hyodotdev/openiap/tree/main/libraries/expo-iap
- Expo Setup: https://www.openiap.dev/docs/setup/expo
- Android Setup: https://www.openiap.dev/docs/android-setup
- Testing: https://www.openiap.dev/docs/guides/testing

### Google

- Google Play Console: https://play.google.com/console/
- Google Play Billing: https://developer.android.com/google/play/billing
- Google Play Developer API: https://developers.google.com/android-publisher
- Purchase Verification: https://developer.android.com/google/play/billing/security
- Real-time Developer Notifications: https://developer.android.com/google/play/billing/getting-ready
- Subscription Management: https://support.google.com/googleplay/android-developer/answer/140504
- One-time Products: https://support.google.com/googleplay/android-developer/answer/1153481

**Package version:** `expo-iap@5.3.1`

**Note:** Verify the installed package's TypeScript definitions before implementing version-specific request and subscription-offer parameters. Do not copy APIs from newer major versions without checking compatibility.