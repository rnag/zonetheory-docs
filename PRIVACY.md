# Zone Theory Privacy Notice

> Last updated December 23, 2026

Zone Theory is an independent workout recording application for Garmin devices, currently supporting the Forerunner 970. It is not affiliated with or endorsed by Orangetheory Fitness, Garmin or Strava.

For support, privacy questions or requests concerning your information, contact [zonetheory.dev@gmail.com](mailto:zonetheory.dev@gmail.com).

## Information used by the app

- **Heart rate and profile settings:** Zone Theory may access current heart rate, recent timestamped heart-rate history and configured heart-rate zones before and during workouts. These are used for live displays and estimated splat points. Pre-recording readings do not earn splat points. The app may also check watch quiet-mode settings.
- **Workout information:** Garmin may record activity type, time, heart rate, distance, speed, cadence, calories and other native activity measurements. Zone Theory may add class and segment identifiers, station transitions, annotations, timestamps, pressure, temperature and altitude.
- **Motion sensors:** Raw accelerometer, gyroscope and magnetometer logging is enabled by default where supported. You can disable Motion sensors in the app's Options before recording without disabling normal activity recording.
- **Settings and recovery:** Preferences, recording checkpoints, pending annotations and bounded troubleshooting logs may persist locally. These can include timestamps, identifiers, recording states, distance, duration, sensor status and error details.

## Workout recording and storage

Garmin stores saved activities as FIT files on your watch. A single class may produce multiple activity files to preserve separate running and cardio statistics.

Automatic recording start is configurable. Quick Test uses real recording sessions and may create saved activities. Discarding a session requests removal of that recording, but troubleshooting information may remain.

Zone Theory does not directly request GPS positioning, collect account credentials or automatically upload complete workout files to the developer.

Garmin may synchronize activities through Garmin Connect and share them with connected services such as Strava according to your settings. These services maintain their own privacy policies and data controls.

Normal workout recording does not require internet connectivity or a Zone Theory account.

## Optional diagnostic reporting

Zone Theory uses Garmin's Communications permission to provide optional wireless diagnostic reporting for troubleshooting, recording reliability and software improvements.

Diagnostic reports may include:

- Application version, build identifier, device model, firmware and Connect IQ API version.
- Randomly generated pseudonymous installation and diagnostic event identifiers.
- Workout timestamps, segment identifiers, station transitions and recording states.
- Application screen, lifecycle, operation and outcome codes.

These reports may reveal workout timing, structure and exercise habits. They do not contain raw heart-rate measurements, heart-rate zone thresholds, raw motion samples, GPS coordinates, distance, pace, complete FIT files, freeform error messages, names, email addresses or Garmin account identifiers.

Reports are transmitted over HTTPS to Zone Theory's backend hosted by Supabase and may be accessed by the developer for troubleshooting and reliability improvements.

Enrollment occurs automatically after your consent, without requiring an account or personal information. Random installation identifiers and authentication credentials are stored locally. Reporting credentials expire after 90 days and may be renewed.

Automatic reporting is disabled by default. You may manually submit reports or enable automatic reporting through Diagnostics. Selecting Stop sharing withdraws reporting consent and cancels pending transmission intent. Local troubleshooting information may remain.

Diagnostic reporting is not required to record or save workouts.

Zone Theory does not use diagnostic information for advertising or sell your personal information.

## Retention and your choices

Saved workouts remain subject to Garmin's storage management and your deletion choices. Manage copies on your watch, Garmin Connect and connected services separately.

Local diagnostic reporting retains up to 64 queued events. Older unprotected events may be replaced, and new events may be dropped when capacity is exhausted. Resetting preferences does not necessarily delete saved workouts or diagnostic information.

Server diagnostic events are subject to scheduled deletion, with a default retention period of 30 days after receipt.

You may clear local diagnostic logs or request deletion of uploaded reports through Diagnostics. These are separate operations.

Remote deletion removes associated diagnostic events from the active database and revokes the installation's reporting identity. Minimal installation identifiers, credential digests and operational metadata may be retained indefinitely to prevent unauthorized re-enrollment or reuse of revoked credentials. Installation metadata is not automatically deleted when reporting credentials expire.

Infrastructure providers may process network metadata, including IP addresses, and maintain operational logs and backups under their own retention practices. Deleted information may remain in backups until those backups expire.

You may contact the developer to request access to, correction of or deletion of diagnostic information associated with your installation. Your installation's deletion reference may be needed to identify the relevant reports.

The developer cannot remotely access or erase your saved watch activities or activities stored by Garmin or Strava.

## Support correspondence

If you contact support, the developer receives your email address, message and any attachments you voluntarily provide. This information is used to respond to your request and investigate reported issues.

Original FIT files and diagnostic logs may contain sensitive information. Share only what is necessary for troubleshooting.

## Changes to this notice

This notice may be updated as Zone Theory's features and data practices change. The latest version will be available at [zonetheory.app](https://zonetheory.app).
