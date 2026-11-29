# BLACKOUT

**An Android framework for controlled research on SMS payload transmission**

BLACKOUT is a native Android app (Kotlin + Jetpack Compose) that sends a binary SMS payload to a target number using a foreground service. It includes an optional Cloudflare Workers backend for subscription and credit management. By default, the app runs fully offline and makes no network requests.

> **Use responsibly.** Test only on devices and SIM cards you own or have explicit written authorization for. Sending unsolicited or bulk messages can cause disruption, incur costs, and violate laws.

## Screenshots

| Home | History | Settings | Admin |
|---|---|---|---|
| ![Home](screenshots/home.jpg) | ![History](screenshots/history.jpg) | ![Settings](screenshots/settings.jpg) | ![Admin](screenshots/admin-panel.jpg) |

## What the app does

1. The user picks a target phone number, a quantity, a SIM slot, and a payload (destination port + data) from the UI in MainActivity.
2. The app checks runtime permissions (SEND_SMS, phone state) and starts a foreground service (SmsService) with the user's parameters.
3. SmsService acquires the correct SmsManager for the chosen SIM slot and calls sendDataMessage(target, port, pdu, …) in a loop for the requested quantity.
4. A persistent notification shows progress; results are written to local history.
5. All operations happen locally in offline mode — no backend is contacted.

## How the SMS payload works

BLACKOUT does not use sendTextMessage(). Instead it uses SmsManager.sendDataMessage() to transmit a raw binary PDU (Protocol Data Unit) — the low-level on-air format of an SMS.

- PDU – a ByteArray built in SmsService (e.g. byteArrayOf(0x01, 0x06, …)) that represents the binary body of the message.
- Destination port – the data-message port (e.g. 2948), which tells the receiving handset/OEM how to route the binary payload.
- Because this is a data SMS (not text), it is typically used for machine-to-machine signaling and is the core of the project's research scope.

## Key source files

| File | Role |
|---|---|
| MainActivity.kt | Jetpack Compose UI, input validation, permission requests, starts the service |
| SmsService.kt | Foreground service; builds the PDU and calls sendDataMessage() for each SIM and quantity |
| HistoryStore / settings | Persists operations, clears data on demand |
| backend/src/ | Optional Cloudflare Worker for subscription / credit / admin |

## Operating modes

| Behavior | Offline (default) | Subscription |
|---|---|---|
| SUBSCRIPTION_ENABLED | false | true |
| Backend required | No | Yes |
| Network requests | None | Cloudflare Worker |
| Credits / payments / admin | Disabled | Enabled |

In offline mode the subscription code paths are bypassed entirely — only device telephony is used. In subscription mode, the app contacts the Worker before each operation to validate credits and record usage. Both the app flag and the Worker config must match.

## Quick start

Android:

    cd android
    cp local.properties.example local.properties   # fill in SDK path & any flags
    ./gradlew :app:assembleDebug

Requirements: JDK 17, Android SDK 35, Gradle 9.5, device/emulator API 29+.

Backend (only for subscription mode):

    cd backend
    npm ci
    cp wrangler.local.jsonc.example wrangler.local.jsonc   # set D1 ID, URL
    cp .dev.vars.example .dev.vars                          # set secrets
    npm test
    npx wrangler deploy

Never commit local.properties, .dev.vars, wrangler.local.jsonc, signing keys, or payment credentials.

## Tech stack

- App: Kotlin, Jetpack Compose, AGP 9.3.3, Gradle 9.5, Java 17, compileSdk/targetSdk 35, min API 29.
- Backend: TypeScript on Cloudflare Workers, D1 (SQLite), NOWPayments, Vitest.

## Repository layout

    .
    ├── android/          # Kotlin app
    ├── backend/          # Cloudflare Worker + D1 schema
    ├── screenshots/
    ├── LICENSE
    └── README.md

## Permissions

- SEND_SMS – to transmit the payload.
- READ_PHONE_STATE / SIM info – to select the correct subscription.
- INTERNET – only used in subscription mode.

Grant these only on a test device you control. "Clear data" in Settings permanently erases local history.

## Contributing

1. Keep PRs scoped to one issue.
2. Run npm test (backend) and build the app before submitting.
3. Never include credentials, .dev.vars, or real user data.
4. Preserve the safety notices above.

## License

Apache License 2.0 — see LICENSE.