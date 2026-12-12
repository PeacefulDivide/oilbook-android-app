# Oilbook: Car Maintenance Log

<p align="center">
  <img src="screenshots/oilbook-1.jpg" alt="Oilbook home screen with a Due soon list" height="320"/>
  <img src="screenshots/oilbook-2.jpg" alt="Oilbook service history for a riding mower" height="320"/>
  <img src="screenshots/oilbook-3.jpg" alt="Oilbook home-screen widgets" height="320"/>
  <img src="screenshots/oilbook-4.jpg" alt="Oilbook PDF service history report" height="320"/>
</p>
<p align="center">
  <em>What's due across the garage, service history, home-screen widgets, and the PDF service history report.</em>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.alttabtechnologies.garagelog">
    <img src="badges/google-play-badge.svg" height="55" alt="Get Oilbook on Google Play"/>
  </a>
</p>

<p align="center">
  <a href="https://developer.android.com/">
    <img src="https://img.shields.io/badge/Platform-Android%208%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform"/>
  </a>
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Language"/>
</p>

---

## The Problem
Oil change stickers fade, receipts get lost, and the mower's last tune-up is a guess. Most maintenance apps only handle cars, want an account, or show ads, and some take your history with them when they shut down.

**Oilbook** keeps the full history of every machine you own in one place: cars, trucks, motorcycles, ATVs, boats, mowers, generators, chainsaws, pressure washers and power tools. It reminds you when something is due, and it works in a garage or barn with no signal, because it never uses the internet at all.

---

## Features

* **Unlimited vehicles and equipment, free:** Each machine tracks an odometer, engine hours, both, or neither.
* **Log a service in a few taps:** Pick the task, then add parts, cost, DIY or shop, notes, and receipt photos.
* **Reminders:** Due by date, mileage or engine hours, with one quiet daily notification.
* **Spec sheets:** Oil type, filter part numbers, tire sizes, torque specs, and spark plug gap for each machine, entered by you, ready to read off at the parts counter.
* **Fuel log:** Fill-ups, fuel economy, and fuel per engine hour, with costs.
* **Starter templates:** Suggested tasks and starting intervals for common machines. Every interval is editable and labeled as a starting point, to be checked against the owner's manual.
* **Home-screen widgets:** See what's due and log a service, fuel or a meter reading without opening the app.
* **Your data stays yours:** Full backup and CSV export are always free, in a documented format. Import from Drivvo, Fuelio, Fuelly and LubeLogger exports.
* **Recently deleted:** Deleted machines and records stay recoverable for 30 days.
* **Garage-friendly design:** Dark theme by default, high contrast, and large buttons that are easy to hit with greasy hands.

---

## Free and Pro

| Feature | Free | Pro |
|---|:---:|:---:|
| Vehicles and equipment | Unlimited | Unlimited |
| Service log, spec sheets, and fuel log | ✅ | ✅ |
| Receipt and part photos | Up to 3 per entry | Unlimited |
| Backup, restore and CSV export | ✅ | ✅ |
| Reminders by date, mileage, or hours | ✅ | ✅ |
| "Whichever comes first" and seasonal reminders | | ✅ |
| Due-date estimates based on your usage | | ✅ |
| Automatic backups to a folder you choose | | ✅ |
| PDF service history (with a hide-costs option) | | ✅ |
| Cost and fuel economy charts | | ✅ |
| Barcode scanning, parts inventory, and shopping list | | ✅ |
| Documents with expiry reminders, custom fields | | ✅ |
| Home-screen widgets | Due count and most urgent item | Full list with quick log buttons |
| Accent colors | | ✅ |

Pro is available monthly, yearly, or as a one-time lifetime purchase, through Google Play. If a subscription ends, nothing you entered is ever locked or hidden.

---

## Private by Design

Oilbook has **no internet permission**, so it cannot send anything anywhere. There are no accounts, ads, analytics or crash-reporting libraries, and no location access: mileage and engine hours are entered by you. The camera is used only when you scan a barcode or take a photo, and backups go only where you choose to save them.

* [Privacy policy](https://peacefuldivide.github.io/oilbook-legal/)

---

## Engineering & Architecture

Oilbook is a native Android app written in Kotlin. The source code is not published here.

* **Architecture:** Single-activity MVVM with Jetpack Compose and Material 3, Hilt for dependency injection, and Kotlin Coroutines and Flow. The code is split into a UI module, a pure-Kotlin domain module, and data, backup, and report modules.
* **Offline enforced by the build:** The manifest strips the internet and network-state permissions, even ones a library tries to add. Custom Gradle tasks fail the build if any network, location, contacts, or storage permission appears in the merged manifest, or if an ad, analytics or crash-reporting library shows up in the dependency tree.
* **Data safety:** Room with UUID keys and soft deletes. Every schema change ships with a tested migration. Backup and restore are all-or-nothing, so a bad file can never leave the database half-written.
* **Reminder math in one place:** Due status, "whichever comes first" rules, seasonal reminders, and usage-based estimates, all live in a single unit-tested domain component. Dates are stored in the phone's local calendar so "today" always compares correctly.
* **Units:** Values are stored in canonical units (km, hours, liters, N·m, kPa), with the user's original unit kept for display. Conversion has its own unit tests.
* **PDF reports without a library:** Service history reports are drawn with Android's built-in `PdfDocument`. Money formatting sits behind an interface, so a test can prove the hide-costs option never prints a price.
* **On-device barcode scanning:** CameraX with the open-source ZXing library. It stores the scanned code only; there is no online lookup.
* **Photos without storage permissions:** The system photo picker and the camera app, with compressed copies kept in app-private storage. Unreferenced files are cleaned up automatically.
* **Widgets:** Built with Jetpack Glance.
* **Licensing enforced in behavior:** Pro goes through Google Play Billing into a single entitlements interface. The last known state is cached, so Pro keeps working offline, and feature code never talks to billing directly.
* **Release quality:** Unit and instrumented tests, R8 code shrinking with resource shrinking, and a signed app bundle.

---

## Tech Stack

* **Language:** 100% Kotlin
* **UI:** Jetpack Compose with Material 3, and Jetpack Glance for widgets
* **Dependency injection:** Hilt
* **Data:** Room (with tested migrations) and DataStore
* **Camera and scanning:** CameraX and ZXing
* **Background work:** WorkManager
* **Reports:** Android `PdfDocument`, with charts drawn on Compose Canvas
* **Billing:** Google Play Billing Library
* **Concurrency:** Kotlin Coroutines and Flow

---

## Distribution & Licensing

Oilbook is published as a managed application via **AltTab Technologies LLC** on **Google Play**, using **Google Play Billing** for license validation, with monthly, yearly, and one-time lifetime Pro options.

---

## Get Oilbook

* **[Get Oilbook on Google Play](https://play.google.com/store/apps/details?id=com.alttabtechnologies.garagelog&pcampaignid=web_share)** *(Official Release)*
* Website: [alttabtech.com/oilbook](https://alttabtech.com/oilbook)
* Support: [support@alttabtech.com](mailto:support@alttabtech.com)

---

*Google Play and the Google Play logo are trademarks of Google LLC. Oilbook is not affiliated with or endorsed by Google.*

*Developed by [AltTab Technologies LLC](https://alttabtech.com)*
