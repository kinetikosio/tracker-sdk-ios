# Testing and going live

[← Kinetikos Tracker SDK for iOS](../README.md)

## Testing

- **Use a real iPhone.** The simulator has no motion recorder, so background recording can't be tested there.
- Point the SDK at `.development` or `.staging`, with a test tenant and that environment's credentials from Kinetikos.
- Background work isn't immediate: iOS decides when background tasks run. Open the app to trigger an upload, or call `syncNow()`.
- Walk to test passive recording: walking periods are detected by iOS and collected later, not live.

## App Store review: no `audio` background mode

Our SDK doesn't require the `audio` background mode.

## Privacy

The SDK ships a privacy manifest (`PrivacyInfo.xcprivacy`). Xcode merges it into your app's privacy report. It declares motion (fitness) data and device model / OS version, linked to the participant and never used for tracking.

## Crash reports

The SDK comes without its debug symbols (dSYM), so when you upload your app Xcode may warn that the archive has no dSYM for `TrackerSDK`. It's only a warning: the upload goes through. If a crash report shows `TrackerSDK` in the crashed thread, send it to Kinetikos with the SDK version (`Tracker.sdkVersion`), and we'll read it.

## Before you release

- [ ] Server: client credentials kept server-side; invite; participant-token endpoint for your app; revoke ([Your backend](backend.md)).
- [ ] Package added; `import TrackerSDK`.
- [ ] Info.plist: `NSMotionUsageDescription`, three `UIBackgroundModes` (no `audio`), three `BGTaskSchedulerPermittedIdentifiers`.
- [ ] Capabilities: Push Notifications, Background Modes.
- [ ] App delegate: `configure`, `registerBackgroundTasks`, push token, remote notification, background session.
- [ ] `tokenProvider` works in the background without UI; returns `nil` when signed out.
- [ ] Consent screen with `consentDocument` and `giveConsent`; withdrawal in settings.
- [ ] `requestPermissions`, then `startTracking` on every launch while signed in.
- [ ] `signOut()` before your own sign-out.
- [ ] `.production` in `Tracker.configure`, with your production credentials on your server.
- [ ] Tested on a real iPhone against development or staging.
