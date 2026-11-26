# GOOGLE PLAY APP PERMISSIONS DECLARATION
**Application:** Namaz Counter (`pk.namazcounter.app`)  
**Target SDK:** 35 (Android 15)

---

### 1. SCHEDULE_EXACT_ALARM Permission Declaration

> [!IMPORTANT]
> **Google Play Policy Compliance for Exact Alarms:**
> Google Play restricts `android.permission.SCHEDULE_EXACT_ALARM` to applications whose core functional purpose requires time-critical precision (such as alarm clocks, timers, and religious prayer time reminders).

#### Console Declaration Form Responses:
- **Core Use Case Category:**  
  👉 **Alarms and Timers / Calendar & Reminders**
- **Why is Exact Alarm required?**  
  👉 "Namaz Counter calculates daily Islamic prayer times based on precise solar coordinates. In Islamic practice, each prayer (Fajr, Dhuhr, Asr, Maghrib, Isha) has an exact, non-negotiable window calculated down to the specific minute. Inexact alarms (which can drift by 15–30 minutes due to Android battery optimization) would cause prayer reminders and the Adhan call to ring after the valid prayer window has expired. Exact timing is fundamental to the application's core religious utility."
- **User Facing Visibility:**  
  The user explicitly configures prayer reminders and Adhan alarms in the application's Settings $\rightarrow$ Reminders & Sounds screen.

---

### 2. FOREGROUND_SERVICE & MEDIA_PLAYBACK Declaration

#### Android 14+ (API 34) Foreground Service Type:
- **Type:** `foregroundServiceType="mediaPlayback"`
- **Associated Service:** `pk.namazcounter.app.reminder.PrayerPlaybackService`
- **Core Functionality:**  
  When an Adhan audio reminder fires at prayer time, `PrayerPlaybackService` initiates audio playback of the selected Adhan recording and displays a prominent notification with an interactive action button: **"Stop Adhan"** (`ACTION_STOP_ADHAN`).
- **Why Background Audio / Media Playback:**  
  Adhan recordings range from 1 to 4 minutes in duration. Android guidelines mandate using a media playback foreground service to maintain audio continuity when the device screen is locked, while providing immediate user control to dismiss or pause playback from the notification tray or lock screen.
- **Cleanup:** The service immediately stops and releases all system resources when playback ends or the user taps "Stop Adhan".

---

### 3. Location Permissions Declaration

- **Permissions:** `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION`
- **Declaration Purpose:**  
  Solely used locally on the device to compute local solar sunrise, zenith, and twilight angles to determine accurate prayer times for the user's city/coordinates.
- **Background Location:**  
  **`ACCESS_BACKGROUND_LOCATION` is NOT requested or used.** Location is only accessed on-demand when the user configures or refreshes their prayer location in Settings.
- **Manual Alternative Provided:**  
  Users can select their city manually from a predefined list without granting GPS permissions.

---

### 4. POST_NOTIFICATIONS Declaration

- **Permission:** `android.permission.POST_NOTIFICATIONS`
- **Purpose:** Standard Android 13+ runtime permission to display prayer time alerts, daily reminders, and ongoing Adhan playback notifications.
- **Opt-in:** Respects user's notification permission choice and system toggles.
