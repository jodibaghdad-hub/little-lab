# Little Lab update notifications (Firebase Cloud Messaging)

The Android client subscribes to the FCM topic `little_lab_updates`. A notification sent to this topic can arrive while the app is in the background or closed by the user (unless Android force-stopped the app, notifications are disabled, or the device has no connectivity).

## One-time Firebase setup
1. Create or select a Firebase project.
2. Add an Android app with package ID `com.oshi.littlelab`.
3. Download the Android `google-services.json` file.
4. In GitHub repository Settings → Secrets and variables → Actions, add either:
   - `GOOGLE_SERVICES_JSON_BASE64`: base64-encoded contents of google-services.json; or
   - `GOOGLE_SERVICES_JSON`: the raw JSON contents.
5. Run the Android APK workflow again. The workflow applies the Google Services Gradle plugin only when this secret is present.

## Sending an update notice
In Firebase Console → Messaging, create a notification and target the topic `little_lab_updates`. Use a clear title such as “تحديث جديد لمختبر الصغار” and include the release version in the message. Tapping the notification opens Little Lab.

## Important limitations
- The Android app asks for notification permission on Android 13+; users can deny or later disable notifications.
- This client does not silently install APKs. The user must approve installation through Android.
- FCM credentials alone do not publish an update. Upload the signed APK to a trusted HTTPS location and include its version and release notes in your update flow.
- Do not put Firebase service-account private keys or Firebase Admin credentials in the APK or public repository.
- A Firebase project and its Android configuration file are required before actual push delivery can be enabled.
