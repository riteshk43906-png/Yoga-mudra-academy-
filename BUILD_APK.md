# Yoga Mudra Academy — Native Android (Kotlin + Jetpack Compose)

This is a 100% native Android application built with **Kotlin 2.0**, **Jetpack Compose**, **Material 3**, and **Navigation Compose** (zero WebViews).

## Requirements
- Android Studio Ladybug (2024.2) or newer
- JDK 17 (bundled with Android Studio)
- Android SDK Platform 35 (minSdk 24 — supports 98%+ of Android phones)

## Step-by-Step APK Generation & Phone Installation

### Option 1: Using Android Studio (Recommended)
1. Unzip `YogaMudraAcademy-Android.zip`.
2. Open **Android Studio** -> **Open** -> select the unzipped `YogaMudraAcademy` folder.
3. Wait for Gradle Sync to download Compose & Material 3 dependencies.
4. **Update your official WhatsApp number** (optional): open `app/src/main/java/com/yogamudra/academy/model/AcademyModels.kt` and edit `WHATSAPP_NUMBER` & `DISPLAY_PHONE`.
5. **Test on phone**: Connect your Android phone via USB (with USB Debugging enabled) and press **Run ▶**.
6. **Build installable Debug APK**:
   - Click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
   - Output file: `app/build/outputs/apk/debug/app-debug.apk`.
   - Transfer `app-debug.apk` to any Android phone and tap to install.
7. **Build Play Store / Signed Release APK**:
   - Click **Build -> Generate Signed App Bundle or APK -> APK**.
   - Create or select your `.jks` keystore and choose the `release` build variant.

### Option 2: Command Line (Gradle)
```bash
# Debug APK (ready to sideload on Android phones)
./gradlew assembleDebug

# Release APK (ProGuard minified)
./gradlew assembleRelease
```

## Included Features
1. Animated Black & Gold Splash Screen with Vector Lotus Emblem
2. Home Dashboard
3. Yoga Classes
4. Zumba Classes
5. Dance Classes
6. Interactive Weekly Class Schedule with Persistent Seat Reservations
7. Student Registration Form with Auto-Generated Academy ID & WhatsApp Confirmation
8. Yoga Membership Plans (Monthly ₹5,000 | 3 Months ₹11,000 | 6 Months ₹21,000)
9. Dance & Zumba Membership Plans (Monthly ₹1,500 | Quarterly ₹4,000 | 6 Months ₹8,500 | Yearly ₹16,000)
10. All Facilities Yearly Membership (₹40,000)
11. Live Online Classes & Native WhatsApp Intent Concierge
