# PRIVACY POLICY FOR NAMAZ COUNTER (MY SALAH)
**Last Updated:** November 26, 2026  
**Application ID:** `pk.namazcounter.app`  
**Developer:** Namaz Counter Team

---

### 1. Introduction

Namaz Counter ("we", "our", or "the application") is committed to protecting your privacy and providing a safe, spiritually uplifting experience for all users, including children, parents, and students.

This Privacy Policy explains how information is handled when you use the Namaz Counter mobile application. 

**Summary of Core Principle:**  
**Namaz Counter is a 100% offline, privacy-first application. We do not collect, store, transmit, monetize, or share any personal information, location coordinates, or prayer records.**

---

### 2. Information Handled by the Application

#### A. Prayer Attendance & Habit Records
- **What is stored:** Daily records of prayers (Fajr, Dhuhr, Asr, Maghrib, Isha), congregation status (Jamaat, Alone, Qada, Missed), Sunnah and Witr counts, earned points, and streaks.
- **Where it is stored:** Strictly on your local device in an encrypted/isolated SQLite Room database (`namaz_counter.db`).
- **Transmission:** Never transmitted to any remote server or third party.

#### B. User Profiles & Display Avatars
- **What is stored:** Custom profile names (e.g. "Ahmad", "Fatima") and optional locally selected profile photos.
- **Where it is stored:** Strictly in the private internal app storage on your device.
- **Transmission:** Never uploaded, synced, or shared externally.

#### C. Geolocation Data (GPS Coordinates)
- **What is used:** Approximate or precise latitude and longitude provided by your device's location services.
- **Why it is used:** Exclusively on-device by mathematical astronomical formulas to calculate accurate solar prayer times (Sunrise, Fajr, Dhuhr, Asr, Maghrib, Isha) for your current geographical position.
- **Transmission:** **Your location never leaves your device.** It is never transmitted across the network, logged on external servers, or accessible to any third party. Users may also enter their city manually without granting location permissions.

#### D. Device Identifiers & Technical Data
- **What is collected:** None. We do not collect Android Advertising IDs (AAID), IMEI, MAC address, or hardware identifiers.

---

### 3. Third-Party Services, SDKs & Analytics

- **No Advertising Networks:** Namaz Counter contains zero ads (No Google AdMob, Unity, AppLovin, etc.).
- **No Analytics / Tracking SDKs:** We do not use Google Analytics, Firebase Analytics, Facebook SDK, Mixpanel, or any behavioral tracking tools.
- **No Crash Reporting Trackers:** Crash data is managed locally without third-party telemetric log uploads.
- **No Third-Party Sharing:** We do not sell, rent, disclose, or trade any user information.

---

### 4. Children's Privacy (COPPA & Google Play Families Policy)

Namaz Counter is designed for all ages, including children and students:
- We comply fully with the Children’s Online Privacy Protection Act (COPPA) and Google Play Families Policy.
- We do not collect personal identifiable information (PII) from children.
- The application contains no social chat, no public sharing mechanisms, and no interactive forums.
- Rewarding animations and streak badges are purely local motivational elements.

---

### 5. Data Storage, Backup, and Deletion

- **Local Storage:** All preferences, audio choices, and prayer histories are stored solely in application-private storage.
- **User-Controlled Export & Backup:** Users can create manual JSON/ZIP database backups or generate PDF reports using Android's native Storage Access Framework (SAF). The user chooses where these files are stored.
- **Complete Data Deletion:**
  - You can delete any profile and its associated history within the app.
  - Clearing application data in Android System Settings or uninstalling the app permanently purges 100% of all data from your device.

---

### 6. Permissions Used by the Application

| Permission | Android Name | Exact Purpose |
| :--- | :--- | :--- |
| **Exact Alarm** | `SCHEDULE_EXACT_ALARM` | Required to ring prayer reminders and Adhan at exact prayer times. |
| **Notifications** | `POST_NOTIFICATIONS` | Required on Android 13+ to display prayer reminder alerts. |
| **Foreground Service** | `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Required on Android 14+ to play Adhan audio files when prayer time arrives with notification controls. |
| **Location** | `ACCESS_COARSE_LOCATION` & `ACCESS_FINE_LOCATION` | Required solely for on-device astronomical calculation of prayer times. |
| **Boot Completed** | `RECEIVE_BOOT_COMPLETED` | Reschedules prayer alarms after the device reboots. |
| **Vibrate** | `VIBRATE` | Provides vibration feedback on reminder triggers. |

---

### 7. Changes to this Privacy Policy

We may update our Privacy Policy periodically to reflect app updates or regulatory requirements. Any updates will be posted with an updated revision date.

---

### 8. Contact Information

For inquiries regarding this Privacy Policy or application privacy practices, please contact:
- **Developer / Publisher:** Namaz Counter Team
- **Email:** *[Owner to provide authorized support email, e.g. support@namazcounter.app]*
- **Project Repository:** Private Repository (`D:\App Matrix\Namaz Counter`)
