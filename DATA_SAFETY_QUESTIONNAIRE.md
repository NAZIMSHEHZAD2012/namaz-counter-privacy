# GOOGLE PLAY CONSOLE — DATA SAFETY QUESTIONNAIRE GUIDE
**Application:** Namaz Counter (`pk.namazcounter.app`)

---

### Step-by-Step Data Safety Form Responses

When completing the **Data safety** section in the Google Play Console, use the following verified answers:

#### 1. Data Collection and Security
- **Does your app collect or share any of the required user data types?**  
  👉 **Select: "No"**  
  *Justification: All prayer records, names, profiles, and calculation settings are stored exclusively on the user's physical device in local SQLite Room and DataStore storage. Nothing is transmitted over the internet to any server or third party.*

- **Is all of the user data collected by your app encrypted in transit?**  
  👉 **Select: "N/A" (or "Yes" if forced by Console)**  
  *Justification: No user data is transmitted over a network.*

- **Do you provide a way for users to request that their data is deleted?**  
  👉 **Select: "Yes"**  
  *Explanation: Users can delete any individual profile, reset database records, or clear application data in device settings, which instantly purges 100% of records permanently.*

---

#### 2. Specific Data Type Audit

| Data Category | Specific Type | Collected? | Shared? | Stored On-Device Only? | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Location** | Approximate Location (`ACCESS_COARSE_LOCATION`) | **No** (Processed locally only) | **No** | Yes | Calculating solar prayer times |
| **Location** | Precise Location (`ACCESS_FINE_LOCATION`) | **No** (Processed locally only) | **No** | Yes | Calculating solar prayer times |
| **Personal Info** | Name / Photos | **No** | **No** | Yes | Local user profile avatars |
| **Financial Info** | Credit card, bank account | **No** | **No** | N/A | App contains zero in-app purchases |
| **Health & Fitness** | Health info | **No** | **No** | N/A | N/A |
| **Messages** | Emails, SMS | **No** | **No** | N/A | Zero messaging capability |
| **Photos & Videos** | Photos / Videos | **No** | **No** | Yes (Local profile photo only) | Local avatar display |
| **App Activity** | Page views, taps | **No** | **No** | N/A | Zero analytics SDKs |
| **Device Identifiers** | AAID, IMEI, MAC | **No** | **No** | N/A | Zero tracking SDKs |

*Google Play Data Safety Rule Note: Google Play guidelines state that if data is processed ephemeral/locally on the device and is never transmitted off the device, it is NOT classified as "Collected" for the purpose of Data Safety disclosure.*

---

#### 3. Summary for Console Reviewers
```text
Namaz Counter is a 100% offline Islamic prayer tracking application. All user profiles, daily prayer attendance logs, and prayer calculations are stored solely in the application's private SQLite database on the physical device. The application does not integrate any analytics SDKs, advertising libraries, or cloud sync services. Geolocation data is accessed strictly on-device to compute solar astronomical prayer times and is never saved, cached externally, or transmitted across any network.
```
