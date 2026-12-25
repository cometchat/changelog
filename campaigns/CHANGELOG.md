# Campaigns v0.2.0 | 2026-12-21

## New
- Email and SMS channels - each app can now create one email channel and one SMS channel and send campaigns on them.
- Email and SMS provider settings - configure SendGrid, Mailgun, Postmark or a custom webhook for email, and Twilio or a custom webhook for SMS, from the notification settings in Campaigns.
- Email tracking - turn on "Enable tracking webhooks (Campaign only)" on a SendGrid, Mailgun or Postmark provider to get a webhook URL for your provider account. Delivered, opened, clicked and bounced events then appear in campaign analytics.
- SMS delivery receipts - turn on "Enable delivery receipts (Campaign only)" on the Twilio provider to see which campaign SMS were delivered or failed.
- Email and SMS templates - build email content with a card builder and a light and dark preview that produces email-client-safe HTML, and write SMS content in a plain-text composer.
- Sequences can stop on email delivered, opened or clicked, and on SMS delivered.
- Per-recipient delivery and engagement on email campaign pages, and per-channel analytics with drill-down by channel.
- Failed email sends show the reason, and email sends the provider could not confirm show as Unconfirmed.
- The recipient picker flags users who have no email address or phone number on file.

## Enhancements
- Sending a campaign is now protected against double submission. A second Send for the same campaign is rejected with an error instead of sending the campaign twice.
- Recipients with no email address or phone number are marked Failed before anything is sent, instead of being reported as sent.
- Turning a provider off now disables it and keeps its saved credentials.
- The retention period now also removes email and SMS delivery records.
- The Campaigns pages now match the CometChat dashboard's design.

## Fixes
- Fixed an issue where delivered and read counts in the campaign list and the campaign page disagreed when an open or click arrived before the delivery event.
- Fixed an issue where changes to template variables were lost if the template was saved without editing the channel content.
<br/>

# Campaigns v0.1.2 | 2026-11-26
## New
- None

## Enhancements
- None

## Fixes
- Fixed an issue where status badges and other controls in the Campaigns dashboard incorrectly displayed dark-theme colours on a light-themed page when the computer's system appearance was set to dark. Draft and Cancelled status badges were particularly affected, appearing as dark grey pills with light grey text. These controls now use the light colour palette.
<br/>

# Campaigns v0.1.1 | 2026-08-20
## New
- None

## Enhancements
- None

## Fixes
- The variables editor previously offered an example name containing a dot (such as `user.name`), which the server does not accept, so following it caused the template to fail to save with no explanation. Invalid names are now rejected as you enter them, and the examples show names that work.
- Templates whose variables have a display label different from the variable name can now be edited and saved repeatedly. Previously, saving such a template renamed the variable behind the scenes, and a label containing a space could leave the template permanently unsavable.
- Values entered for template variables are now correctly filled into the delivered message when the variable has a display label. Previously these were saved against the label rather than the variable name, so the placeholder was left unfilled in the sent notification.
- Creating a template with a name that already exists now shows an error message. Previously the error appeared far below the visible area of the page, so the save appeared to do nothing.
<br/>

# Campaigns v0.1.0 | 2026-05-27
## New
- Campaigns - create and send notification campaigns to a selected set of users, either immediately or scheduled for a later date and time, with the option to cancel before they go out.
- Recipients - add recipients by searching and selecting users directly, or by uploading a CSV. Per-recipient values can be supplied as CSV columns so each person receives a personalised message.
- Templates - build reusable message templates with separate content per channel. Templates are versioned, so editing one does not alter campaigns that were already sent. They can be organised into categories, labelled, and moved through draft, approved and archived states.
- Template variables - define placeholders such as `{{name}}` that are replaced with real values for each recipient at send time. Supports text, image and action-link values, with optional defaults when a recipient has no value of their own.
- Multi-step sequences - chain several template steps that advance automatically after a configurable wait, and stop early once the recipient has engaged. Stop conditions match the channel: delivered, read or engaged for the in-app feed; delivered or clicked for push.
- Channels - deliver to the in-app notification feed and to mobile push, configured per app.
- Push provider setup - configure Apple (APNs), Firebase (FCM) and custom push providers from the dashboard.
- In-app notification feed - delivered messages appear in an in-app feed with per-user unread counts, and a configurable retention period that purges older items automatically.
- Send Notification from the Users page - send a one-off transactional notification to a specific user, or a group of users, using an existing template.
- Analytics - delivery and engagement reporting across the whole app, with drill-down by campaign, by template, by channel and by individual user.
- Plain-text fallback - templates carry alternative text used when push is suppressed or rich content cannot be rendered.

## Enhancements
- None

## Fixes
- None
<br/>
