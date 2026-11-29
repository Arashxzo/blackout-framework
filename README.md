# BLACKOUT

**An Android telephony research framework for controlled testing of SMS payload transmission.**

BLACKOUT is a native Android application built with Kotlin and Jetpack Compose. It sends a crafted binary SMS payload (a WAP Push PDU) to a target handset via `SmsManager.sendDataMessage()`. Because the PDU carries a malformed length field, decoding it on the receiving device triggers a `NegativeArraySizeException` in `WapPushOverSms.decodeWapPdu`, which is not caught in `InboundSmsHandler` and terminates the `com.android.phone` process — dropping any active call, including emergency calls, without any interaction from the victim.

The application ships with a full UI in English and Persian, a foreground sending service, local history, a panic-wipe option, and an optional Cloudflare Workers backend that adds subscription, credit, and payment management. By default, it runs fully offline and makes no network requests.

> **Use responsibly.** This is a proof-of-concept for authorized security research only. Test exclusively on devices and SIM cards you own or have explicit written authorization to test. Using it against systems or people without consent is illegal and strictly prohibited.

## Screenshots

| Home | History | Settings |
|---|---|---|
| ![Home](screenshots/home.jpg) | ![History](screenshots/history.jpg) | ![Settings](screenshots/settings.jpg) |

## How it works

1. The user selects a target number (manually or auto-filled from an active SIM), picks a SIM slot, and enters the payload quantity. The flow is split into three terminal-style steps inside `MainActivity`.
2. Runtime permissions (`SEND_SMS`, `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`) are requested on the first launch. Once granted, the app starts the foreground service `SmsService` via `ContextCompat.startForegroundService()`.
3. `SmsService` acquires the correct `SmsManager` for the selected subscription (`createForSubscriptionId` on Android 12+, `getSmsManagerForSubscriptionId` below), then loops `quantity` times, calling:

   ```kotlin
   smsManager.sendDataMessage(target, null, 2948.toShort(), pdu, null, null)
   ```

   Each iteration is followed by a one-second delay.
4. A persistent notification shows progress, and log lines are streamed to the UI through `SmsEventBus`. On completion, results are written to local history.
5. In offline mode, no network request is ever made. In subscription mode, credits are validated against the Worker before sending, and the balance is decremented by the exact quantity.

## Payload

The payload is the raw byte array that `SmsService` passes to `sendDataMessage()`:

```
01 06 88 80 80 80 00 BE
```

It is sent as a **WAP Push data SMS** to destination port **2948**. When the receiving handset decodes this malformed PDU, the WAP Push parser attempts to allocate an array with a negative length, which the telephony stack does not catch, killing `com.android.phone` and briefly cutting the connection.

## Application features

- **Terminal-style UI** in Jetpack Compose with a green-on-black theme
- **Three-step flow** — target → SIM → quantity
- **Auto-filled target** — the sender's own number on another active SIM is suggested automatically
- **Foreground service** with notification-based progress and an in-app log stream
- **Local history** stored as JSON in `SharedPreferences` via Gson; entries can be inspected, copied, or cleared
- **Panic wipe** — clears `SharedPreferences`, deletes the cache directory, and restarts the app
- **Bilingual** — full English and Persian strings (`stringsEn` / `stringsFa`)
- **First-run legal disclaimer** — must be accepted before the app becomes usable

### Operating modes

The app supports two modes, selected at build time via `android/local.properties`:

| Behavior | Offline (default) | Subscription |
|---|---|---|
| `SUBSCRIPTION_ENABLED` | `false` | `true` |
| Backend required | No | Yes |
| Network requests | None | Cloudflare Worker |
| Credit checks | Skipped | Required before each send |
| Admin panel | Hidden | Unlocked via 5-tap Device ID |
| Payments | Disabled | NOWPayments |

These values are injected into `BuildConfig`:

```groovy
buildConfigField "String",  "BACKEND_URL",         "\"${backendUrl}\""
buildConfigField "boolean", "SUBSCRIPTION_ENABLED", "${subscriptionEnabled}"
```

If `SUBSCRIPTION_ENABLED=true` and `BACKEND_URL` is still the placeholder, the app refuses to start and shows a configuration error screen instead of the main UI.

### Admin panel (subscription mode only)

The admin tab is hidden by default. It becomes visible after tapping the Device ID in Settings five times and authenticating with a password that is sent to the Worker as `Authorization: Bearer <password>`. Sections:

- **Dashboard** — total users, total revenue, total SMS sent
- **Users** — search by Device ID, set credits, ban / unban, delete
- **Transactions** — payment records with status
- **Plans** — edit name, price (USD), credit amount, and active state

## Backend (optional)

A TypeScript Cloudflare Worker backed by a D1 (SQLite) database. It provides:

- Device registration and credit lookup
- Credit consumption on each send
- Payment invoices via NOWPayments
- Plan listing for the client
- Admin routes for users, transactions, plans, and stats

The Worker only runs when `SUBSCRIPTION_ENABLED=true` is set consistently in both the Android build and the Worker configuration.

## Tech stack

**Android**

- Kotlin `2.2.10`, Jetpack Compose (BOM `2024.06.00`), Material 3
- Android Gradle Plugin `9.3.3`, Gradle `9.5`, Java `17`
- `compileSdk` / `targetSdk` `35`, `minSdk` `29` (Android 10)
- Application ID `com.arashxzo.blackout`
- Release build: `minifyEnabled true` + `shrinkResources true` (R8)
- OkHttp `4.12.0` for subscription-mode networking
- Gson `2.10.1` for local history serialization

**Backend**

- TypeScript on Cloudflare Workers
- Cloudflare D1 for storage
- NOWPayments for payment processing
- Vitest with the Cloudflare Workers test environment

## Permissions

Declared in `AndroidManifest.xml`:

| Permission | Purpose |
|---|---|
| `SEND_SMS` | Transmit the PDU |
| `READ_PHONE_STATE` | List active SIM subscriptions |
| `READ_PHONE_NUMBERS` | Auto-fill the sender's own number |
| `INTERNET` / `ACCESS_NETWORK_STATE` | Subscription mode only |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` | Foreground sending service |
| `POST_NOTIFICATIONS` | Progress notification (Android 13+) |

In offline mode, the two network permissions are declared but never used — no call is made to `BACKEND_URL`.

## Repository layout

```text
.
├── android/
│   ├── app/
│   │   ├── src/main/
│   │   │   ├── AndroidManifest.xml
│   │   │   └── java/com/arashxzo/blackout/
│   │   │       ├── MainActivity.kt
│   │   │       └── SmsService.kt
│   │   ├── build.gradle
│   │   └── proguard-rules.pro
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradle.properties
│   ├── gradlew / gradlew.bat
│   ├── gradle/wrapper/
│   └── local.properties.example
├── backend/
│   ├── src/                 # Cloudflare Worker
│   ├── test/                # Backend tests
│   ├── schema.sql           # D1 schema
│   ├── .dev.vars.example
│   └── wrangler.local.jsonc.example
├── screenshots/
├── LICENSE
└── README.md
```

## Disclaimer

For authorized security research and testing on devices and SIM cards you own or have explicit permission to test. Do not use against systems or people without consent. Sending unsolicited or bulk messages can cause disruption, incur costs, and violate laws.

## License

Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE).