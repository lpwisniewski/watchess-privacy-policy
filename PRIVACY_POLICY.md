# Privacy Policy — Watchess

**Last updated: April 3, 2026**

Watchess ("the app") is a Wear OS chess client for Lichess.org, developed by Loïc Wisniewski. This privacy policy explains what data the app collects, how it is used, and your rights.

---

## 1. Data Collected

### Lichess OAuth Token
When you sign in via the companion phone app, an OAuth 2.0 access token is obtained from Lichess.org using the PKCE flow. This token is:
- Stored **locally on your device** using Android's `EncryptedSharedPreferences`
- Transmitted once to your Wear OS watch via the Wearable Data Layer API (a local Bluetooth/Wi-Fi channel between your phone and watch)
- Never sent to any server other than `lichess.org`

### Lichess Account Data
The app fetches your Lichess username and active games from the Lichess API (`lichess.org`). This data is:
- Displayed within the app
- Cached locally on the watch using `SharedPreferences` for faster startup
- Never stored on any external server

---

## 2. Data NOT Collected

The app does **not** collect:
- Personal identification information beyond your Lichess username
- Location data
- Device identifiers
- Analytics or usage statistics
- Crash reports

---

## 3. Third-Party Services

The app communicates exclusively with **Lichess.org** (`https://lichess.org`). Please refer to [Lichess's privacy policy](https://lichess.org/privacy) for details on how they handle your data.

No third-party analytics, advertising, or tracking SDKs are included.

---

## 4. Data Sharing

Your data is never sold, rented, or shared with any third party. The only external communication is with the Lichess API, which is necessary for the app to function.

---

## 5. Data Retention & Deletion

Your OAuth token and cached game data are stored locally on your device. You can delete all data at any time by:
- Tapping **Logout** in the app settings, which clears the stored token
- Uninstalling the app, which removes all locally stored data

---

## 6. Security

The OAuth token is stored using Android's `EncryptedSharedPreferences`, which encrypts data at rest using AES-256-GCM. Transmission to your watch uses the Android Wearable Data Layer, a local encrypted channel.

---

## 7. Children's Privacy

Watchess is not directed at children under the age of 13. We do not knowingly collect any personal data from children.

---

## 8. Changes to This Policy

If this policy changes, the updated version will be posted at this URL with a revised date.

---

## 9. Contact

If you have any questions about this privacy policy, please contact:

**Loïc Wisniewski**  
GitHub: [lpwisniewski](https://github.com/lpwisniewski)
