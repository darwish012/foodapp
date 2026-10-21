# Food Ordering Apps for Buyers and Sellers

An Android food-ordering project with separate buyer and seller applications, built in Android Studio using Kotlin. Buyers browse shops and products, manage a cart, and submit orders for collection or delivery to an entered address. Sellers manage their catalog and respond to incoming orders. Both applications use Firebase for authentication, shared data, and uploaded images.

## What is implemented

- Email/password registration and sign-in through Firebase Authentication.
- Buyer shop browsing, product lists, quantity controls, and a cart stored in Realtime Database.
- Cart totals with a 5% addition, address entry or shop collection, and order-status updates.
- Seller product creation, editing, deletion, quantity management, and image uploads.
- Seller order actions for acceptance/preparation, rejection, and delivery completion.
- Buyer and seller profile editing with profile images.

## Repository structure

| Path | Contents |
| --- | --- |
| [buyer/](buyer/) | Independent Android Studio/Gradle project for the buyer app. |
| [seller/](seller/) | Independent Android Studio/Gradle project for the seller app. |
| `buyer/app/src/main/java/com/example/signaling/` | Shop browsing, products, cart, address, order status, authentication, profiles, adapters, and data models. |
| `seller/app/src/main/java/com/example/signaling/` | Product management, incoming orders, authentication, profiles, adapters, and data models. |
| `buyer/app/src/main/res/`, `seller/app/src/main/res/` | XML layouts, themes, strings, and image resources. |
| `buyer/app/google-services.json`, `seller/app/google-services.json` | Firebase Android client configuration. |
| `buyer/gradle/`, `seller/gradle/` | Gradle wrapper files. |
| ZIP files inside `buyer/` and `seller/` | Additional archived project snapshots. The unpacked projects are available for direct inspection. |

## Requirements and configuration

The checked-in projects specify:

| Setting | Value |
| --- | --- |
| Gradle wrapper | 8.0 |
| Android Gradle Plugin | 8.0.0 |
| Kotlin plugin | 1.9.0 |
| Android compile / target SDK | 34 |
| Minimum Android SDK | 23 |
| Java / Kotlin compilation target | 1.8 |

Use Android Studio with SDK 34 installed and a JDK compatible with the configured Android Gradle Plugin. The compilation target is recorded above; the repository does not separately pin the build JDK.

Configure a Firebase project with email/password authentication, Realtime Database, and Cloud Storage. Place the corresponding Android client configuration in each app's `app/google-services.json`. Both apps must use the same backend to exchange shops, products, carts, and orders. Database and Storage rules are not included.

The code accesses Realtime Database nodes named `buyers`, `sellers info`, `sellers`, and `sellers orders`, using Firebase user IDs as keys. Register a seller and populate its catalog to provide shops and products for the buyer app.

## Build and run

Open `buyer/` or `seller/` as its own project in Android Studio, sync Gradle, select an emulator or Android device, and run the `app` configuration.

Alternatively, from the repository root in PowerShell:

```powershell
Set-Location buyer
.\gradlew.bat assembleDebug
Set-Location ..\seller
.\gradlew.bat assembleDebug
```

On a POSIX shell, use `sh gradlew assembleDebug` from each project directory. Debug APKs are generated at `app/build/outputs/apk/debug/app-debug.apk` within each project. With a device connected, `.\gradlew.bat installDebug` on Windows or `sh gradlew installDebug` on a POSIX shell installs the selected app.

Both projects currently use application ID `com.example.signaling`. Use separate devices/emulators when testing buyer and seller together; installing one over the other uses the same Android package identity.

The seller registration model includes the entered password in the shop object written to Realtime Database. Review that behavior before using real accounts. This repository does not contain a backend export, payment integration, or packaged release APK.

## Tech stack

Kotlin, Android XML layouts, AndroidX, Material Components, RecyclerView, ViewPager, Gradle Kotlin DSL, Firebase Authentication, Firebase Realtime Database, and Firebase Cloud Storage.

## Author

Abdelrahman Darwish ([GitHub @darwish012](https://github.com/darwish012)).
