# Privacy Policy for Namaz Counter

**Application Name:** Namaz Counter (نماز کاؤنٹر)  
**Package Name / Application ID:** `pk.namazcounter.app`  
**Developer Identity:** Dastak Do  
**Contact Email:** dev@namazcounter.app  
**Effective Date:** November 26, 2026  
**Policy Version:** 1.1.1  
**Hosting URL:** https://nazimshehzad2012.github.io/namaz-counter-privacy/

---

## 1. Overview and Core Philosophy

Welcome to **Namaz Counter** ("we," "our," or "the App"), developed by **Dastak Do**. Namaz Counter is an offline-first Islamic prayer tracking and spiritual habit-building application designed to help Muslims maintain their daily prayers, monitor consistency, and calculate accurate prayer times.

We believe that spiritual worship and personal habits are sacred and private matters. Therefore, Namaz Counter is built on a fundamental principle: **Zero Data Collection, Zero Third-Party Tracking, and 100% Local-First Data Ownership.**

- **We do NOT collect, transmit, sell, or rent your personal data.**
- **We do NOT require an account, registration, login, email address, or phone number.**
- **We do NOT operate any remote servers or cloud databases to harvest your prayer records.**
- **All your data stays exclusively on your own Android device.**

---

## 2. Information We Do NOT Collect

To provide absolute clarity in compliance with Google Play Developer Policies:

- **No Personal Identifiers:** We do not collect names, email addresses, phone numbers, postal addresses, or government IDs.
- **No Account Credentials:** The app does not have a login system, passwords, or authentication tokens.
- **No Financial Data:** The app is free from in-app purchases, payment gateways, credit card processing, or financial tracking.
- **No Device Identifiers or Telemetry:** We do not collect Advertising IDs (AAID), IMEI numbers, MAC addresses, Android IDs, or hardware serial numbers.
- **No Third-Party Analytics or Advertising:** We do not integrate tracking SDKs (e.g., Google Analytics, Firebase Analytics, Facebook SDK, AppsFlyer) or advertising networks (e.g., AdMob, Unity Ads).

---

## 3. Information Processed Locally on Your Device

All information processed by Namaz Counter is stored locally within the application's private, sandboxed internal storage on your device.

### 3.1. Profile Information
- **What is stored:** Profile display name, avatar emoji, profile color theme, and optional profile photograph.
- **Purpose:** Enables individual users or family members to track their prayer consistency under distinct local profiles.
- **Storage mechanism:** Saved locally in the internal SQLite database (`namaz_counter_db`) and private app directory (`profile_photos/`). Never transmitted over the internet.

### 3.2. Prayer Records & Attendance History
- **What is stored:** Daily attendance marks for the five obligatory prayers (Fajr, Dhuhr, Asr, Maghrib, Isha), Sunnah prayers, Witr, Takbeer-e-Oola confirmations, prayer streaks, milestone achievements, and gamified progress points.
- **Purpose:** Visualizing daily, monthly, and annual prayer habits and generating personal progress reports.
- **Storage mechanism:** Saved strictly in the local Room database on your physical device.

### 3.3. Location Information & Coordinates
- **Android Permissions:** `android.permission.ACCESS_FINE_LOCATION` and `android.permission.ACCESS_COARSE_LOCATION`.
- **Purpose:** Used solely to calculate accurate local prayer times (Fajr, Sunrise, Dhuhr, Asr, Maghrib, Isha) and solar angles based on your geographic latitude, longitude, and timezone.
- **How it is used:** Location access is requested **only while the app is open (foreground)** when you tap "Use My Location" in the settings or setup screen.
- **Background tracking:** Namaz Counter **NEVER** accesses, tracks, or monitors your location in the background.
- **Data storage:** Geographic coordinates (latitude, longitude, and time zone) are saved strictly inside the device's local DataStore preferences. They are never sent to our servers or any external entity.
- **Offline Alternative:** Granting location permissions is completely optional. Users can select their city from a built-in offline list of cities or manually type geographic coordinates without enabling GPS permissions.

### 3.4. Photographs and Media
- **Purpose:** Allowing users to personalize their local profile with an optional profile photo.
- **Access Method:** Handled via the secure Android System Photo Picker (`ActivityResultContracts.GetContent`).
- **Permissions:** The app does **NOT** request camera permissions (`android.permission.CAMERA`) or broad storage access (`READ_EXTERNAL_STORAGE`).
- **Processing:** Selected images are subsampled, cropped, and saved directly to the app's sandboxed private storage directory (`context.filesDir/profile_photos`). They are never analyzed, uploaded, or shared.

### 3.5. Audio & Custom Sound Imports
- **Purpose:** Playing Adhan and notification alerts when prayer times arrive.
- **Audio Files:** The app includes high-quality built-in Adhan and chime recordings. Users may also optionally import their own audio file (such as a preferred Adhan recording) from their device storage.
- **Access Method:** Uses Android Storage Access Framework (SAF) to read the selected file.
- **Storage:** Imported audio files are copied directly into the app's private sandboxed folder (`prayer-sounds`). No external audio or microphone recording permissions are used.

### 3.6. Backups and Exported Reports
- **Local JSON Backup:** Users can manually export or schedule automatic local backups of their prayer records and profiles. The backup file is a JSON archive stored in a device folder explicitly selected by the user via Android's Storage Access Framework (`OpenDocumentTree`).
- **PDF Report Generation:** The app can generate monthly and yearly prayer attendance summary cards in PDF format. These are compiled entirely on-device without internet access and saved or shared only upon user request.

---

## 4. Device Permissions and Justifications

Namaz Counter requests only the minimum permissions necessary to perform its advertised offline prayer features:

| Permission | Technical Name | Purpose & User Benefit | Type |
|---|---|---|---|
| **Precise Alarms** | `SCHEDULE_EXACT_ALARM` | Required to trigger Adhan alarms and prayer reminders at the exact calculated prayer times. | System |
| **Notifications** | `POST_NOTIFICATIONS` | Displays prayer reminders, Adhan notifications, and daily spiritual encouragement messages (Android 13+). | Optional Runtime |
| **Foreground Service (Media)** | `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Allows continuous playback of the full Adhan or prayer audio alerts when triggered, preventing Android OS from prematurely stopping playback. | System |
| **Approximate Location** | `ACCESS_COARSE_LOCATION` | Calculates local prayer times based on network-level city coordinates. | Optional Runtime |
| **Precise Location** | `ACCESS_FINE_LOCATION` | Calculates high-precision solar prayer times based on exact GPS coordinates. | Optional Runtime |
| **Boot Completed** | `RECEIVE_BOOT_COMPLETED` | Automatically reschedules your daily prayer alarms after your device is rebooted. | System |
| **Vibration** | `VIBRATE` | Vibrates the device when prayer alerts and alarm notifications trigger. | System |
| **Wake Lock** | `WAKE_LOCK` | Briefly awakens the device processor to deliver scheduled prayer notifications accurately. | System |

---

## 5. Third-Party Services and Data Sharing

- **Third-Party SDKs:** Namaz Counter does **not** include any third-party software development kits (SDKs) for marketing, advertising, user profiling, or behavioural tracking.
- **Data Sharing:** We do not share, sell, rent, disclose, or transfer any user data to third parties, partners, advertisers, or cloud providers under any circumstances.
- **External Links:** If the app provides a link to an external resource (such as this Privacy Policy hosted on GitHub Pages), clicking that link will open your external web browser, which is governed by the respective website's privacy policy.

---

## 6. Data Retention, Security, and Deletion

### 6.1. Data Retention
All data created in Namaz Counter is retained solely on the local device hardware for as long as the user chooses to keep the application installed.

### 6.2. Data Security
Because data is never transmitted over the internet, your records are protected from network interception and cloud breaches. The app utilizes Android's application sandbox security model, which isolates Namaz Counter's internal SQLite database and file storage from other apps installed on the device.

### 6.3. User Data Control and Deletion
You maintain complete control over your data:
1. **Delete Individual Profiles:** You can edit or delete any profile (and its associated prayer logs and avatar images) directly inside the Profiles screen.
2. **Reset Settings:** You can reset application configurations to default values in Settings > Advanced Options.
3. **Delete Backups:** Backup files stored on your device storage can be deleted at any time using any file manager.
4. **Complete Data Eradication:** To permanently erase all records, profiles, cached prayer times, and settings:
   - Go to Android **Settings > Apps > Namaz Counter > Storage & Cache > Clear Storage / Clear Data**.
   - Alternatively, simply **uninstall** the Namaz Counter app from your device. Upon uninstallation, the Android operating system automatically and irrevocably deletes all app-private storage, databases, and photos.

---

## 7. Children's Privacy (COPPA & Google Play Families Policy)

Namaz Counter is an educational and religious worship tracking tool designed for the entire family, including children learning how to perform and track daily prayers:

- **No Personal Information Collected:** The app does not collect personal information from any user, regardless of age.
- **COPPA & GDPR-K Compliance:** We fully comply with the Children's Online Privacy Protection Act (COPPA), the General Data Protection Regulation (GDPR-K), and Google Play's Families Policy.
- **Safe Environment:** The app contains zero advertisements, zero behavioral profiling, zero third-party tracking, and zero in-app purchases, ensuring a safe and clean experience for children and youth.

---

## 8. Changes to This Privacy Policy

We may periodically update this Privacy Policy to reflect changes in application features, legal requirements, or Google Play policies. Any changes will be published immediately on our official GitHub Pages policy URL:

**https://nazimshehzad2012.github.io/namaz-counter-privacy/**

The "Effective Date" at the top of this policy indicates when the latest modifications took effect. We encourage users to check this page occasionally for updates.

---

## 9. Developer Identity and Contact Information

If you have questions, feedback, or concerns regarding this Privacy Policy or the data protection practices of Namaz Counter, please contact us:

- **Developer:** Dastak Do
- **App Name:** Namaz Counter (`pk.namazcounter.app`)
- **Developer Email:** dev@namazcounter.app
- **Privacy Policy URL:** https://nazimshehzad2012.github.io/namaz-counter-privacy/
- **GitHub Repository:** https://github.com/NAZIMSHEHZAD2012/namaz-counter-privacy
