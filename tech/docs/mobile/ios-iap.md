# iOS In-App Purchase 

**Package:** `expo-iap@5.3.1`  
**Platform:** iOS  
**Payment framework:** Apple StoreKit 2  
**Store management:** App Store Connect

## 1. Overview

Apple In-App Purchase (IAP) allows users to purchase digital products and subscriptions directly inside an iOS application.

The integration consists of four main components:

| Component | Responsibility |
|---|---|
| Apple Developer Portal | App identifier and capabilities |
| App Store Connect | Product and subscription configuration |
| `expo-iap` | Native purchase integration |
| Backend API | Transaction verification and entitlement management |

### Purchase flow

```text
React Native App
      |
      v
   expo-iap
      |
      v
   Apple StoreKit 2
      |
      v
   App Store Payment
      |
      v
 Purchase Transaction
      |
      v
 Backend Verification
      |
      v
 Update User Entitlement
      |
      v
 finishTransaction()
```

Apple also sends subscription lifecycle events to the backend through App Store Server Notifications V2.

---

## 2. Apple Developer Portal Setup

### 2.1 Create App Identifier

1. Open https://developer.apple.com/account/
2. Navigate to Certificates, Identifiers & Profiles.
3. Select Identifiers.
4. Create or select an existing App ID.
5. Configure the Bundle ID to match the application.

Example:

```text
com.example.myapp
```

### 2.2 Enable In-App Purchase

1. Open the App ID configuration.
2. Check that In-App Purchase capability is available and enabled.
3. Save the configuration.

When using Expo, regenerate or rebuild the native project if the native configuration changes.

Also verify the In-App Purchase capability in Xcode:

```text
ios/
  MyApp.xcworkspace
```

Select the application target:

```text
Signing & Capabilities
  → + Capability
  → In-App Purchase
```

---

## 3. App Store Connect Setup

Open https://appstoreconnect.apple.com/

### 3.1 Complete Agreements

Navigate to:

```text
Business
  → Agreements
```

Complete the required agreements for paid applications and In-App Purchases.

Also complete:

- Banking information.
- Tax information.
- Legal information.

Products may not be available for purchase until the required agreements and financial information are approved.

### 3.2 Create In-App Purchase Products

Navigate to:

```text
My Apps
  → Select Application
  → Monetization
  → Subscriptions / In-App Purchases
```

Apple supports four product types:

| Product Type | Description | Example |
|---|---|---|
| Consumable | Can be purchased multiple times | Coins, points |
| Non-Consumable | One-time permanent purchase | Premium unlock |
| Auto-Renewable Subscription | Automatically renews | Monthly / Yearly membership |
| Non-Renewing Subscription | Expires without automatic renewal | 30-day access |

For membership or premium subscriptions, use **Auto-Renewable Subscription**.

### 3.3 Create Subscription Group

For auto-renewable subscriptions:

1. Create a Subscription Group.
2. Add subscription products to the group.
3. Configure subscription levels if multiple tiers exist.
4. Configure subscription duration.

Example:

| Product ID | Duration |
|---|---|
| `com.example.pro.monthly` | 1 Month |
| `com.example.pro.yearly` | 1 Year |

Both products belong to the same Subscription Group if they represent different durations of the same membership.

### 3.4 Configure Product Information

For each product, configure:

- Product ID (unique identifier).
- Reference Name.
- Subscription Duration (if applicable).
- Price.
- Localization.
- Display Name.
- Description.
- Review Screenshot.

Example Product IDs:

```text
com.example.pro.monthly
com.example.pro.yearly
com.example.coins.100
```

Product IDs must match exactly between App Store Connect and the application code.

---

## 4. React Native Integration

### 4.1 Install Package

```bash
npm install expo-iap@5.3.1
```

Verify the installed version:

```bash
npm ls expo-iap
```

### 4.2 Configure Expo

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

Keep existing Expo plugins and configuration.

### 4.3 Generate Native Project

IAP requires native modules and cannot run inside Expo Go.

Generate and build a custom development client:

```bash
npx expo prebuild
npx expo run:ios
```

Or use EAS Build:

```bash
eas build --platform ios --profile development
```

After changing native configuration, rebuild the development client.

### 4.4 Import APIs

Main APIs:

```typescript
import {
  useIAP,
  ErrorCode,
  type Purchase,
} from 'expo-iap';
```

| API | Responsibility |
|---|---|
| `useIAP()` | Manage StoreKit connection and purchase events |
| `fetchProducts()` | Fetch product information |
| `requestPurchase()` | Start a purchase |
| `finishTransaction()` | Finish a processed transaction |
| `getAvailablePurchases()` | Retrieve available purchases |
| `restorePurchases()` | Restore previous purchases |

### 4.5 Initialize IAP and Fetch Products

Use the `useIAP` hook to manage the store connection and purchase listeners.

```typescript
import { useEffect } from 'react';
import { useIAP } from 'expo-iap';

const PRODUCT_IDS = [
  'com.example.pro.monthly',
  'com.example.pro.yearly',
];

export function useStore() {
  const {
    connected,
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
      type: 'subs',
    }).catch(console.error);
  }, [connected, fetchProducts]);

  return {
    connected,
    subscriptions,
    requestPurchase,
    finishTransaction,
    restorePurchases,
    availablePurchases,
  };
}
```

Product metadata returned by Apple includes:

- Product ID.
- Display name.
- Description.
- Localized price.
- Currency.
- Subscription information.

Use Apple's localized `displayPrice` instead of hardcoding prices in the application.

### 4.6 Implement Purchase

For iOS subscription purchases:

```typescript
const purchaseSubscription = async (productId: string) => {
  await requestPurchase({
    request: {
      apple: {
        sku: productId,
      },
    },
    type: 'subs',
  });
};
```

Important:

`requestPurchase()` starts the native payment flow. It does not provide the final purchase result directly.

Handle successful purchases through `onPurchaseSuccess` and errors through `onPurchaseError`.

### 4.7 Handle Purchase Result

Example:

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
        // Verify transaction with backend.
        const result = await api.verifyPurchase({
          purchase,
        });

        if (!result.isValid) {
          throw new Error('Invalid purchase');
        }

        // Update local user state if necessary.
        await refreshUserEntitlements();

        // Finish transaction after successful processing.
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

      console.error('Purchase failed:', error);
    },
  });

  return null;
}
```

Mount the purchase manager at application level so purchase events can be handled even when the user navigates away from the purchase screen.

**Important rules:**

- Always verify transactions on the backend.
- Do not grant premium access based only on a client callback.
- Call `finishTransaction()` after successful verification and fulfillment.
- Do not finish a transaction when temporary verification errors occur; retry processing instead.
- Ensure transaction processing is idempotent.

---

## 5. Restore Purchases

Apple requires a restore mechanism for non-consumable purchases and subscriptions.

Provide a Restore Purchases button in the application.

Example:

```typescript
const restore = async () => {
  try {
    await restorePurchases();

    // Process availablePurchases and verify them
    // against the backend.

  } catch (error) {
    console.error('Restore failed:', error);
  }
};
```

The backend must associate verified purchases with the currently authenticated user.

Do not assume that restoring purchases automatically grants access without verification.

---

## 6. Backend Integration

The backend is responsible for verifying transactions and managing user entitlements.

### 6.1 Transaction Verification

Use Apple's App Store Server API and signed transaction information from StoreKit 2.

Recommended flow:

```text
Mobile App
    |
    | Purchase transaction
    v
Backend API
    |
    | Verify transaction with Apple
    v
App Store Server API
    |
    | Verified transaction
    v
Backend Database
    |
    | Update entitlement
    v
Return purchase status
```

Backend responsibilities:

- Verify transaction authenticity.
- Verify Bundle ID and product ID.
- Check transaction and subscription status.
- Prevent duplicate transaction processing.
- Associate transactions with authenticated users.
- Store original transaction identifiers.
- Update user entitlements.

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
  original_transaction_id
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

Use `transaction_id` as a unique identifier to prevent duplicate fulfillment.

### 6.2 App Store Server Notifications V2

Configure server notifications to keep subscription status synchronized.

Navigate to:

```text
App Store Connect
  → My Apps
  → Select Application
  → App Information
  → App Store Server Notifications
```

Configure:

- Production Server URL.
- Sandbox Server URL.
- Notification Version: V2.

Example:

```text
POST /api/webhooks/apple-iap
```

Handle important events:

| Notification | Action |
|---|---|
| SUBSCRIBED | Activate subscription |
| DID_RENEW | Extend subscription |
| DID_CHANGE_RENEWAL_STATUS | Update auto-renew status |
| DID_FAIL_TO_RENEW | Handle billing issue |
| EXPIRED | Expire entitlement |
| REFUND | Process refund |
| REVOKE | Revoke entitlement |

Verify Apple's signed payload before processing notifications.

Notifications must be processed idempotently because the same event may be delivered more than once.

---

## 7. Testing

### 7.1 Create Sandbox Tester

Navigate to:

```text
App Store Connect
  → Users and Access
  → Sandbox
  → Testers
```

Create a dedicated Sandbox Apple Account.

Do not use your personal Apple Account as a sandbox tester.

### 7.2 Test on Physical Device

Install a development build on a real iOS device.

Test the following:

- Product list retrieval.
- Successful purchase.
- User cancellation.
- Failed purchase.
- Duplicate purchase.
- Subscription renewal.
- Subscription expiration.
- Restore purchases.
- Transaction verification.
- App restart with unfinished transactions.

### 7.3 TestFlight

TestFlight uses Apple's sandbox environment for In-App Purchases.

Test purchases do not charge real money.

Before production release, verify the complete flow using a TestFlight build.

---

## 8. Production Checklist

### Apple Configuration

- [ ] App ID created.
- [ ] In-App Purchase capability enabled.
- [ ] Bundle ID matches App Store Connect.
- [ ] Paid agreements completed.
- [ ] Banking and tax information completed.
- [ ] IAP products created.
- [ ] Subscription groups configured.
- [ ] Product pricing and localization configured.

### Application

- [ ] `expo-iap@5.3.1` installed.
- [ ] Custom development build generated.
- [ ] Products fetched successfully.
- [ ] Purchase flow implemented.
- [ ] Purchase success and error callbacks handled.
- [ ] Transaction verification integrated.
- [ ] `finishTransaction()` implemented.
- [ ] Restore Purchases implemented.

### Backend

- [ ] App Store Server API integration.
- [ ] Transaction verification.
- [ ] Transaction deduplication.
- [ ] User entitlement management.
- [ ] App Store Server Notifications V2.
- [ ] Refund and expiration handling.
- [ ] Sandbox and production environments supported.

### Release

- [ ] Sandbox testing completed.
- [ ] TestFlight testing completed.
- [ ] IAP products submitted for review.
- [ ] IAP review information provided.
- [ ] Production purchase flow verified.

---

## 9. Official Documentation

- Apple Developer: https://developer.apple.com/in-app-purchase/
- App Store Connect: https://appstoreconnect.apple.com/
- StoreKit: https://developer.apple.com/documentation/storekit
- App Store Server API: https://developer.apple.com/documentation/appstoreserverapi
- Server Notifications V2: https://developer.apple.com/documentation/appstoreservernotifications
- Expo IAP: https://www.openiap.dev/docs/setup/expo
- Expo IAP GitHub: https://github.com/hyodotdev/openiap/tree/main/libraries/expo-iap

**Package version:** `expo-iap@5.3.1`

**Note:** Check the installed package TypeScript definitions when implementing version-specific APIs. Do not copy APIs from newer major versions without verifying compatibility.