---
title: Privacy Policy
permalink: /privacy-policy/
---

**Effective date:** 2026-06-25
**Last updated:** 2026-06-25

This policy explains what StreetHoop does with your personal data and why. We try to keep it short and honest. If anything is unclear, write to us.

## 1. Who we are

StreetHoop is an independent project run by **Mattia Fazio**, based in Italy. Mattia is the data controller under the GDPR.

Contact: **mattia.fazio@gmail.com**

There is no dedicated DPO at this stage of the pilot. The same address is used for any privacy request.

## 2. What we collect and why

We only process data we actually need to run the app. Here is the full list, broken down by source.

### 2.1 Firebase Authentication (when you sign in)

- Email address
- Display name
- Profile photo URL (if your sign-in provider gives us one)

**Lawful basis:** Art. 6(1)(b) GDPR — necessary to provide the service you asked for (an account).

### 2.2 Your user profile in Firestore (`users/{uid}`)

- Username, optional bio, preferred language
- Role (regular user, tester, admin)
- IDs of the playgrounds you have visited
- IDs of any badges you have earned

**Lawful basis:** Art. 6(1)(b) — needed to give you a working profile, badges and visit history.

### 2.3 Check-ins (`checkins/{id}`)

When you check in at a playground we store: your user ID, the playground ID, the timestamps, plus the optional vibe tag and message you typed.

**Lawful basis:** Art. 6(1)(b) — this is the core feature of the app.

### 2.4 Posts (`posts/{id}`)

When you post in a playground feed we store: your user ID, the text content, an optional photo URL and reaction counts.

**Lawful basis:** Art. 6(1)(b).

### 2.5 Firebase Crashlytics

When the app crashes we send Google a crash report. It includes device model, operating-system version, build variant and your user ID so we can correlate the crash with your account if you write to support.

This **cannot be disabled** from the in-app consent screen because we need it to keep the app stable during the pilot.

**Lawful basis:** Art. 6(1)(f) — legitimate interest in keeping the service from breaking. We have weighed this against your privacy and consider it proportionate because the data is limited to diagnostics, retained for a short period by Google, and never used for marketing.

### 2.6 Firebase Analytics

Aggregate, pseudonymous usage stats (which screens are opened, which buttons get tapped). **Off by default.** Only enabled if you tap "Accept" on the consent screen shown at onboarding.

**Lawful basis:** Art. 6(1)(a) — your consent. You can withdraw it any time from the device's app settings; we will add an in-app toggle in a future release.

The consent decision is stored locally on your device under the keys `consent_analytics_v1` and `consent_decided_v1`.

### 2.7 Location

Your device's location is used **on the device only** for two things:

1. Showing playgrounds near you on the map
2. Triggering the geofence that suggests a check-in when you arrive at a court

Your location is **never written to our database** as a user record. It stays on your phone.

**Lawful basis:** Art. 6(1)(b) — required for the map/geofence features you turned on.

## 3. Who else processes your data

We use Google Firebase as our backend. Firebase processes your data on our behalf as a sub-processor:

- **Firebase Authentication** (Google Ireland Ltd.)
- **Cloud Firestore** — data is stored in the multi-region `eur3` configuration (European Union)
- **Firebase Crashlytics**
- **Firebase Analytics** (only if you opted in)

Google's own privacy terms apply on top of ours: https://firebase.google.com/support/privacy

We do not sell your data. We do not share it with advertisers. We do not run ad networks in the app.

## 4. How long we keep your data

- **Active accounts:** for as long as the account exists.
- **Deleted accounts:** when you tap "Delete account" in Settings, your Firestore profile, check-ins and posts are removed, and your Firebase Auth account is deleted. Crashlytics records may persist on Google's side for up to 90 days before they age out.
- **Backups:** Firestore automated backups can retain residual copies for up to 30 days after deletion.

## 5. Your rights under GDPR

You have the right to:

- **Access** the data we hold about you
- **Rectify** anything wrong (mostly editable in-app)
- **Erase** your account and all associated content via Settings → "Delete account" (this calls our `DeleteAccountUseCase` flow)
- **Withdraw consent** for Analytics at any time
- **Portability** — ask us for an export of your Firestore documents
- **Lodge a complaint** with the Garante per la protezione dei dati personali (https://www.garanteprivacy.it)

For anything that is not self-service, write to **mattia.fazio@gmail.com** and we will reply within 30 days.

## 6. Children

StreetHoop is not intended for users under **13 years old**. We do not knowingly collect data from anyone under 13. If you believe a child has signed up, write to us and we will delete the account.

## 7. International transfers

Firestore data lives in the EU. Some Firebase services (Auth, Crashlytics) may transfer data to Google's US infrastructure under the EU-US Data Privacy Framework adequacy decision.

## 8. Security

Access to user data is governed by Firestore security rules in this repo. Admin accounts can read user documents only to perform moderation tasks described in our Terms of Service. We do not store passwords; authentication is delegated to Firebase.

## 9. Changes to this policy

If we change anything material we will update the effective date at the top and, where the change affects you, surface a notice inside the app. Continuing to use StreetHoop after the new date means you accept the updated policy.

## 10. Questions

**mattia.fazio@gmail.com** — fastest way to reach us.
