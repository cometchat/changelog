# Moderation v1.5.2 | 2026-12-08
## New
- None
## Enhancements
- None
## Fixes
- Fixed an issue where creating or editing the same rule or keyword list at the same time could create duplicate entries.
- Simultaneous edits to the same rule or keyword list now return a `409` conflict error instead of a server error, so the request can be safely retried.

# Moderation v1.5.0 | 2026-11-04
## New
- Introduced Custom API payload version 2, which includes previous conversation messages along with their moderation statuses, providing additional context for moderation decisions.
## Enhancements
- None
## Fixes
- None

# Moderation v1.4.2 | 2026-10-30
## New
- None
## Enhancements
- None
## Fixes
- Metadata-only edits to blocked messages are now saved without changing their blocked status.

# Moderation v1.4.1 | 2026-10-20
## New
- None
## Enhancements
- None
## Fixes
- Metadata-only updates no longer re-trigger moderation on blocked messages.
- Re-evaluated messages no longer appear twice in AI moderation history.
- Default keyword list categories can no longer be changed.

# Moderation v1.4.0 | 2026-10-06
## New
- Introducing the `moderation_engine_failed` webhook, which fires when AI or Custom API moderation fails to return a decision.
## Enhancements
- None
## Fixes
- None

# Moderation v1.3.0 | 2026-06-13
## New
- None
## Enhancements
- None
## Fixes
- Fixed an issue where valid regex patterns were incorrectly rejected as "greedy" when creating rules or keyword lists.
- Fixed an issue where captions on file and audio messages were not moderated for restricted words.


# Moderation v1.2.0 | 2026-04-01
## New
- None
## Enhancements
- Added filter support to the Moderation Logs API, enabling more efficient retrieval of moderation logs data based on specific criteria.
## Fixes
- Resolved an issue where OpenAI moderation did not trigger on the first message sent by a new user in a chat.

# Moderation v1.1.0 | 2026-03-31
## New
- Added malware and virus scanning capability that checks file attachments for threats. It supports configurable rules with file type filtering.
## Enhancements
- None
## Fixes
- None

# Moderation v1.0.11 | 2026-01-28
## New
- None
## Enhancements
- None
## Fixes
- Fixed an issue where secured media files were inaccessible from Moderation logs in the Dashboard when Token-Based File Access was enabled.

# Moderation v1.0.10 | 2025-11-19
## New
- None
## Enhancements
- None
## Fixes
- Fixed an issue where manually approved messages that originated from previously flagged or blocked items did not appear in the Reviewed Messages list. These messages now display as expected.
- Resolved an issue where media files were not moderated when Token Based File Access was enabled.


# Moderation v1.0.9 | 2025-10-28
## New
- None
## Enhancements
- None
## Fixes
- Fixed an issue where the **blocked message event** in Moderation was not delivered in realtime to users and webhooks.
  This issue was introduced in **Moderation v1.0.8** in the **US region**.


# Moderation v1.0.8 | 2025-10-23
## New
- Added support for Flag and Review, allowing both users and AI to flag messages for review.
## Enhancements
- None
## Fixes
- None
<br/>

# Moderation v1.0.7 | 2025-08-05
## New
- None
## Enhancements
- Added support for real-time moderation events in the frontend, which will enable the UI to reflect moderation actions immediately.
## Fixes
- None
<br/>

# Moderation v1.0.6 | 2025-05-19
## New
- Added support for OpenAI integration, enabling automated moderation using stored OpenAI prompts.
- Introduced support for custom Moderation APIs, allowing developers to apply their own logic for content control.
## Enhancements
- None
## Fixes
- Fixed an issue where regex input validation failed when creating a list of regex with commas.
<br/>


# Moderation v1.0.5 | 2025-05-14
## New
- None
## Enhancements
- Enhanced the AI sentence similarity model to deliver more accurate and relevant results, improving response precision and overall user experience.
## Fixes
- None
<br/>

# Moderation v1.0.4 | 2025-03-28
## New
- None

## Enhancements
- None
## Fixes
- Added validation to ensure proper format and accuracy when creating regex-based keyword filters.   
<br/>

# Moderation v1.0.3 | 2024-11-26
## New
- AI Similarity Matching: Added support for AI-based similarity matching, allowing it to identify and match similar sentences effectively.
- Toxicity Detection: Added the ability to detect toxic content in chat messages.
- Sentiment Analysis: Added provision for sentiment analysis to gauge the emotional tone of chat messages.
- Filters Support: Added filters for Sender's and Receiver's messages based on properties like UID, GUID, name, created at, type, etc.
- Approve Blocked Messages: Provision to approve previously blocked messages.
- Enabled moderation support for edited messages.

## Enhancements
- None
## Fixes
- None   
<br/>


# Moderation v1.0.2 | 2024-08-07
## New

-   None

## Enhancements

-   None

## Fixes

-   Resolved the issue with the video moderation service so that it only processes when the video rule is active.   
<br/>


# Moderation v1.0.1 | 2024-08-07
## New

-   None

## Enhancements

-   None

## Fixes

-   Resolved an issue that prevented the moderation service from processing audio and file messages.   
<br/>


# Moderation v1.0.0 | 2024-08-07
## New

-   Introduced new AI-powered advanced moderation for text and media messages.

## Enhancements

-   None

## Fixes

-   None   
<br/>








