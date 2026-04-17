**Privacy Policy**

This privacy policy applies to the MySongPrint app (hereby referred to as "Application") for mobile devices that was created by xy36 (hereby referred to as "Service Provider"). The Application is provided "AS IS". This policy describes what data the Application processes, where it is stored, and with whom it is shared.

**Summary**

MySongPrint does not operate its own backend and does not collect personal data on servers controlled by the Service Provider. The Application connects directly from your device to Spotify in order to access your playlists and control playback, and uses the device camera to scan QR codes locally. No analytics, tracking, or advertising SDKs are integrated.

**Information the Application Processes**

The Application processes the following categories of data strictly for the purpose of providing its features:

*   **Spotify account data:** When you sign in with Spotify, the Application uses the official Spotify OAuth (Authorization Code with PKCE) flow. Based on the OAuth scopes you grant, the Application may read your Spotify user profile (including your display name and the email address associated with your Spotify account), your private and collaborative playlists and their tracks, and your current playback state. It may also send playback control commands (play, pause, skip) to Spotify on your behalf.
*   **Authentication tokens:** Spotify access and refresh tokens are stored locally on your device using the operating system's secure storage (Android Keystore / iOS Keychain) via the `flutter_secure_storage` library. These tokens never leave your device except when sent directly to Spotify's servers to authorize API calls.
*   **Camera data (QR scanning):** The Application uses the device camera to scan QR codes. Camera frames are processed locally on your device in real time and are never transmitted, stored, or uploaded. Only the decoded text content of the QR code is used by the Application.
*   **Generated PDFs:** The Application generates printable PDF cards from your playlist data on your device. These PDFs are created locally and are only shared when you explicitly choose to print or share them via the system share/print dialog.

The Application does not collect your IP address, device identifiers, location, usage analytics, crash reports, or advertising identifiers. The Application does not use Artificial Intelligence (AI) technologies to process your data.

**Third Party Services**

The Application interacts with the following third-party service:

*   **Spotify** — Used for authentication and to access your Spotify account content. All communication happens directly between your device and Spotify. The Service Provider has no access to the data that Spotify receives or returns. Spotify's handling of your data is governed by Spotify's own privacy policy: https://www.spotify.com/legal/privacy-policy/

Beyond Spotify, the Application does not transmit data to any other third-party service operated by or on behalf of the Service Provider.

**Data Storage and Retention**

*   Spotify authentication tokens and any cached playlist data are stored **locally on your device**. They are not transmitted to the Service Provider.
*   You can delete all stored data at any time by signing out within the Application or by uninstalling the Application. Uninstallation removes the secure storage used by the Application.
*   The Service Provider does not operate any server that stores personal data belonging to users of the Application.

**Your Rights (GDPR)**

If you are located in the European Economic Area, you have the right to access, rectify, erase, restrict, or object to the processing of your personal data, and the right to data portability. Because the Service Provider does not store personal data on its own infrastructure, these rights are exercised as follows:

*   **Data held by Spotify:** Contact Spotify directly using the mechanisms described in their privacy policy.
*   **Data held locally on your device:** Sign out of the Application or uninstall it to remove all locally stored data.

You also have the right to lodge a complaint with a supervisory authority.

**Permissions**

The Application requests the following device permissions:

*   **Camera** — Required to scan QR codes. Used locally only. You can revoke this permission in your device settings at any time.
*   **Internet** — Required to communicate with Spotify's servers.

**Security**

Authentication tokens are stored using the operating system's dedicated secure-storage facilities (Android Keystore / iOS Keychain). Communication with Spotify is performed exclusively over HTTPS. No security measure is absolute, and the Service Provider cannot guarantee the security of data transmitted over the internet.

**Children**

The Application is not directed to children under the age of 13, and the Service Provider does not knowingly collect data from children. If you believe a child has provided personal data to the Service Provider, please contact the email address below so it can be addressed. You must also be at least 16 years of age to consent to the processing of your personal data in countries where that age threshold applies.

**Changes**

This Privacy Policy may be updated from time to time. The Service Provider will notify you of any changes by updating this page with the new Privacy Policy. You are advised to review this Privacy Policy regularly for any changes. Continued use of the Application after changes are posted is deemed approval of those changes.

This privacy policy is effective as of 2026-04-17.

**Your Consent**

By using the Application, you consent to the processing of your information as described in this Privacy Policy.

**Contact Us**

If you have any questions regarding privacy while using the Application, please contact the Service Provider by email at xy36.development@gmail.com.
