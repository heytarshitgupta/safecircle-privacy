# SafeCircle Privacy Policy

**Effective date:** 27 November 2026  
**Developer:** Tarshit Gupta  
**Privacy contact:** safecircle.helpdesk@gmail.com

SafeCircle is an Android app for sharing location with family circles, monitoring journeys, recording evidence, and sending emergency SOS alerts. This policy explains how SafeCircle handles your information and how you can manage it.

## Account and circle information

SafeCircle uses Supabase Auth for email-and-password sign-in. We store your account ID, email address, display name, phone number, and circle membership information to manage your account, invitations, and circle features.

SafeCircle uses phone numbers from your circle members’ profiles to address emergency alerts. SafeCircle does not read your device’s address book.

## Location, journeys, and device status

After you sign in and enter a circle, SafeCircle can track your precise location if you grant location permission. If you also grant background location permission, tracking can continue while you are not using the app.

SafeCircle sends coordinates, speed, heading, battery level, charging status, and update time to Supabase to support the family map and safety features. It saves timestamped location points during active journeys and outside active journeys while tracking is running. SafeCircle uses this information for location sharing, location history, safe zones, journey monitoring, and SOS alerts.

Ending a journey returns SafeCircle to regular tracking. You can stop tracking by signing out or revoking SafeCircle’s location permission in Android settings.

## Motion sensors and SOS events

SafeCircle processes accelerometer and gyroscope readings on your device to detect supported SOS gestures, impacts, and falls. Raw motion sensor readings stay on your device and are not uploaded.

SafeCircle can store SOS event details, including the time, location, and status of an event, in Supabase. It uses this information to display and send emergency alerts.

## Audio and video evidence

With the required camera or microphone permission, you can start evidence capture by tapping the SOS widget three times within three seconds or using the Silent SOS trigger inside the app. Recording can run in the background or while the phone is locked where Android and your device allow it. If the camera is unavailable, SafeCircle can fall back to audio-only recording.

Audio and video files are saved in SafeCircle’s private app storage on your device. SafeCircle does not upload those media files to Supabase. When you are signed in and have an active circle, SafeCircle may send recording details to Supabase, including your account and circle IDs, an associated SOS event ID when available, the recording time, duration, file size, and local file path.

You can delete local recordings in the Evidence Vault. Deleting a recording there does not remove its associated metadata from Supabase. If you export a copy to Downloads, you can delete that copy separately through your device’s file manager.

## Emergency SMS and WhatsApp alerts

If you grant SMS permission, SafeCircle can automatically send emergency SMS messages to circle contacts. Alert messages can contain a map link with your coordinates at the time the message was prepared.

If you enable SafeCircle’s Android Accessibility Service, it can read WhatsApp interface elements to locate the message field and Send button, enter the SOS message, and send it automatically to selected recipients. If the service is disabled, SafeCircle opens WhatsApp with a prefilled message for you to send. You can disable the service in Android Accessibility settings.

Mobile carriers and WhatsApp process recipient information and alert content when their respective channels are used. Recipients may retain copies of messages they receive.

## Who receives information

- Circle members can receive location, device status, and SOS information through SafeCircle’s circle features. Emergency message recipients can receive the alert text and location link.
- Supabase provides authentication, database storage, and real-time updates for SafeCircle.
- Google Maps Platform, OpenStreetMap lookup services such as Nominatim and Overpass, and OSRM may receive coordinates or location queries when SafeCircle looks up nearby facilities or requests directions.

SafeCircle does not include ads, analytics SDKs, or third-party crash-reporting SDKs.

## Permissions, storage, and retention

You can manage SafeCircle’s permissions under Android Settings → Apps → SafeCircle → Permissions. Revoking permissions can affect the features that use them.

SafeCircle stores account, circle, location, journey, SOS, and recording metadata in Supabase. The app does not automatically expire these records. They remain in Supabase until removed. Local evidence files remain in private app storage until removed, and exported copies are managed separately.

## Account deletion and privacy requests

To request deletion of your SafeCircle account and associated data, email safecircle.helpdesk@gmail.com with the subject “SafeCircle account deletion request.” Include the email address linked to your account so we can identify it. Please do not send your password.

For questions about this policy or requests concerning your personal information, email safecircle.helpdesk@gmail.com.
