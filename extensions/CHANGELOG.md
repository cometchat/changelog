# Extensions v3.0.19 | 2026-12-09
## New
- None

## Enhancements
- None

## Fixes
- Added a safeguard in the Email Notification extension to detect and clear stale pending-email markers when unread-message email notifications stop being delivered for a conversation. This helps prevent notifications from becoming indefinitely blocked and ensures subsequent email alerts can be delivered as expected.
<br/>

# Extensions v3.0.18 | 2026-09-26
## New
- None

## Enhancements
- None

## Fixes
- Fixed an issue where BMP image attachments received thumbnail URLs that did not resolve, preventing previews from being displayed. BMP images are now converted before resizing, and thumbnails are served as JPEGs.
<br/>

# Extensions v3.0.17 | 2026-08-13
## New
- None

## Enhancements
- None

## Fixes
- Fixed an issue where editing a message could attach empty Link Preview data, including for plain-text messages and apps without the Link Preview extension enabled.
- Fixed an issue where sending a plain-text message without URLs could attach an empty Link Preview field.
- Fixed an issue where Link Preview generation returned no preview when a provider metadata service was unavailable, rate-limited, or returned an error, including for YouTube video links. Previews are now generated from the page's own metadata in these cases.
<br/>

# Extensions v3.0.16 | 2026-06-09
## New
- None

## Enhancements
- None

## Fixes
- Fixed an issue in the Link Preview extension where cached URL metadata could become outdated and display incorrect preview information.
- Fixed an issue in the Link Preview extension where preview metadata was not refreshed after a message was edited.
<br/>

# Extensions v3.0.15 | 2026-03-13

## New
- Enabled Notifications for Polls.
- Enabled Notifications for Reminders.

## Enhancements
- None

## Fixes
- None
</br>

# Extensions v3.0.14 | 2025-09-09

## New
- Introduced notifications for agentic messages.

## Enhancements
- None

## Fixes
- None
</br>

# Extensions v3.0.10 | 2025-05-07
## New
- None

## Enhancements
- None

## Fixes
- Fixed an issue where the Thumbnail Generation, Collaborative Document, Collaborative Whiteboard, and Avatar extensions were not working in the UAE due to the cometchat.io domain being blocked. An alternate domain has been added to restore functionality in the UAE.
</br>

# Extensions v3.0.9 | 2025-04-17
## New
- None.

## Enhancements
- None.

## Fixes
- Fixed an issue where message translations caused @mentions to break.
- Resolved a performance issue in the Data Masking Filter extension where the email regex pattern led to excessive CPU usage.
- Fixed a compatibility issue that prevented the settings page from loading for the Report Message and Report User extensions when using Firefox.
</br>

# Extensions v3.0.8 | 2025-01-23
## New

- None.

## Enhancements

- None.

## Fixes

- Fixed a bug in the Avatars extension for users without an avatar caused by a missing null check during the set avatar operation.   
<br/>


# Extensions v3.0.7 | 2025-01-01
## New

- None.

## Enhancements

- None.

## Fixes

- Fixed an issue where VoIP notifications sent via Apple Push Notifications service (APNs) failed intermittently for one-on-one calls.   
<br/>


# Extensions v3.0.5 | 2024-11-20
## New

- None

## Enhancements

- Added a new setting to the Push notifications extension to control the trimming of the message text in notifications.

## Fixes

- None   
<br/>


# Extensions v3.0.4 | 2024-11-19
## New

- None

## Enhancements

- Modified the Push Notifications extension to allow removal of sender metadata, receiver metadata, and message metadata from the message object in the push payload. This helps ensure the payload size remains within the 4 KB limit set by Firebase Cloud Messaging (FCM) and Apple Push Notifications service (APNs), preventing push notification delivery failures.

## Fixes

- Fixed a bug in the Push Notifications extension by including the required `content-available` key in the FCM payload for React Native on iOS.
- Fixed a bug in the Push Notifications extension by including the `sound` and `icon` keys in the FCM payload for Android.   
<br/>


# Extensions v3.0.3 | 2024-08-07
## New

-   None

## Enhancements

-   None

## Fixes

-   Fixed a bug in the Push notifications extension that notified deactivated users for messages sent in groups.   
<br/>


# Extensions v3.0.2 | 2024-08-07
## New

-   None

## Enhancements

-   None

## Fixes

-   Fixed a bug in Push notifications extension that stopped sending badge count details to APNs native and FCM HTTP v1 API.
   
<br/>


# Extensions v3.0.1 | 2024-08-07
## New

-   None

## Enhancements

-   Modified feature Push Notifications extension to ensure support for the new FCM HTTP v1 APIs.

## Fixes

-   None   
<br/>


# Extensions v3.0.0 | 2024-08-07
## New

-   None

## Enhancements

-   None

## Fixes

-   Fixed an issue with the thumbnail generation not working correctly with token-based file access.
   
<br/>
