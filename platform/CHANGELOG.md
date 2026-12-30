# Platform v3.4.0 | 2026-12-10
## New
- Introducing the `usage_threshold_approaching` and `usage_threshold_breached` webhooks, which fire when an app's MAU or PCC usage approaches or reaches its plan limit.

## Enhancements
- None

## Fixes
- None

# Platform v3.3.3 | 2026-11-12
## New
- None

## Enhancements
- Webhook requests now time out if the endpoint doesn't respond in time.

## Fixes
- None

# Platform v3.3.2 | 2026-10-16
## New
- None

## Enhancements
- Improved call status updates by automatically retrying failed attempts, helping keep call logs and webhooks accurate during temporary interruptions.

## Fixes
- None

# Platform v3.3.1 | 2026-10-06
## New
- Introducing the moderation_engine_failed webhook, which fires when AI or Custom API moderation fails to return a decision.

## Enhancements
- None

## Fixes
- None

# Platform v3.2.2 | 2026-09-02
## New
- Introducing pinned messages, pinned conversations, and saved messages. Pin and save actions now emit real-time socket events. message pins broadcast to all conversation participants, while conversation pins and saved messages sync only to the acting user's other devices.

## Enhancements
- None

## Fixes
- None

# Platform v3.2.1 | 2026-09-02
## New
- Added webhook support for Pin events. Four new triggers are now introduced: message_pinned, message_unpinned, conversation_pinned, and conversation_unpinned.

## Enhancements
- None

## Fixes
- None

# Platform v3.2.0 | 2026-07-30
## New
- Added a new `transcription_generated` webhook event that notifies the application when a call transcript is ready. This makes it easier to automatically access completed transcripts and use them in workflows without repeatedly checking for updates.

## Enhancements
- None

## Fixes
- None

# Platform v3.1.0 | 2026-07-29
## New
- Added call transcriptions, making it easier to review conversations after a call ends. Completed transcripts are available alongside the associated call, and calls can now be quickly filtered based on whether a transcript is available.

## Enhancements
- None

## Fixes
- None

# Platform v3.0.21 | 2026-05-28
## New
- Added webhook support for Campaign events (notifications, feed items, push notifications, campaign lifecycle).

## Enhancements
- None

## Fixes
- None

# Platform v3.0.20 | 2026-05-26
## New
- Added real-time campaign notification delivery over WebSocket.

## Enhancements
- None

## Fixes
- None
<br/>

# Platform v3.0.19 | 2026-04-07
## New
- None

## Enhancements
- None

## Fixes
- Improved the performance of the List Call Logs API, resulting in reduced latency when handling large datasets.
<br/>

# Platform v3.0.18 | 2026-03-10
## New
- None

## Enhancements
- Upgraded the platform version to improve overall stability and reliability.
- Added filter support to the Call Logs API, enabling more efficient retrieval of call log data based on specific criteria.

## Fixes
- None
<br/>

# Platform v3.0.17 | 2026-02-16
## New
- None

## Enhancements
- None

## Fixes
- Resolved an issue where webhooks were not triggered when using the `markConversationAsRead()` and `markConversationAsDeleted()` functions, preventing read and delivery events from being properly communicated.
<br/>

# Platform v3.0.16 | 2025-12-09
## New
- None

## Enhancements
- None

## Fixes
- Resolved an issue where message tags were missing from real-time messages. This was introduced during WebSocket code optimizations released on August 5, 2025
<br/>

# Platform v3.0.15 | 2025-11-05
## New
- None

## Enhancements
- Added a provision to improve the reliability of processing extensions and legacy webhooks by introducing a more robust queuing mechanism.

## Fixes
- None
<br/>

# Platform v3.0.14 | 2025-10-28
## New
- None

## Enhancements
- None

## Fixes
- Fixed issues with the `getOnlineUserCount` and `getOnlineGroupMemberCount` SDK methods, where the APIs called by these methods were returning CORS errors. This issue originated with the WebSocket infrastructure maintenance on August 5, 2025.
<br/>

# Platform v3.0.13 | 2025-10-23
## New
- None

## Enhancements
- Added support for app-level configuration to enable sequential execution of member management operations in the Add Members API.

## Fixes
- None
</br>

# Platform v3.0.12 | 2025-08-06
## New
- None

## Enhancements
- Added support for real-time moderation events in the frontend, which will enable the UI to reflect moderation actions immediately.
  
## Fixes
- None
</br>

# Platform v3.0.11 | 2025-05-07
## New
- None

## Enhancements
- Added support for generating token-based media URLs compatible with the UAE region.
  
## Fixes
- None
</br>

# Platform v3.0.10 | 2025-04-15
## New
- None

## Enhancements
- Added webhook support for the following call events: `call_ended`, `call_rejected`, `call_unanswered`, and `call_busy`

## Fixes
- None
   
<br/>

# Platform v3.0.9 | 2025-03-31
## New
- None

## Enhancements
- Improved the reliability of webhook data delivery by adding automatic retries for failed requests.

## Fixes
- None
   
<br/>


# Platform v3.0.8 | 2025-03-21
## New
- None

## Enhancements
- None

## Fixes
- Resolved an issue where edited messages were not undergoing moderation as expected.
- Improved validation for regex-based keyword filters in moderation to ensure correct format and accuracy.   
<br/>


# Platform v3.0.7 | 2025-03-19
## New
- Service for **Conversation & Advanced Search**, allowing users to quickly find specific messages and conversations with improved filtering options.

## Enhancements
- None

## Fixes
- None   
<br/>


# Platform v3.0.6 | 2025-02-24
## New
- None

## Enhancements
- None

## Fixes
- Fixed an issue where the threaded message count was included even when the **Include Thread Replies** setting was turned off.
- Resolved an issue where messages remained unread even after being marked as read.   
<br/>


# Platform v3.0.5 | 2025-02-14
## New
- None

## Enhancements
- Added support for moderation webhooks, enabling automated moderation workflows.

## Fixes
- None   
<br/>


# Platform v3.0.4 | 2024-08-28
## New

-   None.

## Enhancements

-   None.

## Fixes

-   Resolved an issue where the client-side libraries and web browsers were caching the pre-signed URL leading to Access Denied error.   
<br/>


# Platform v3.0.3 | 2024-08-07
## New

-   Introduced the new read by all and delivered to all events for the messages sent in a group.

## Enhancements

-   Optimized the performance for the unread message count service.

## Fixes

-   None.   
<br/>


# Platform v3.0.2 | 2024-08-07
## New

-   Introduced the insights that can allow the dashboard to show the following graphs:
    -   Messaging insights
        -   Messaging Activity
        -   Messages Sent
        -   Messages Delivered
        -   Messages Read
        -   Messages By Conversation Type
        -   Average Messages Across Conversations
        -   Message Types Sent
        -   Thread Messages
        -   Average Word Count
        -   Average Character Count
        -   New Conversations
        -   Active Conversation Distribution
        -   Message Engagement Frequency
        -   Number Of Messages Before First Image
        -   Engagement Progression By Message Type
        -   Average First Response Time
        -   Month Over Month New Messages
        -   Average Response Time Per Day
        -   Average Response Time
        -   Chat To Calls Conversion
        -   Month Over Month Active Conversations
        -   Pre-Call Messaging
        -   Reactions Count
        -   Number Of Mentions
        -   Messages Before Conversation Churn
        -   Conversation Churn Time Distribution
    -   Voice & Video insights
        -   Call Duration
        -   Call Participation
        -   Concurrent Calls Heatmap
        -   Call Duration Distribution
        -   Calls Per Day
        -   Calling Engagement Frequency
    -   Users & Groups insights
        -   Top 10 Users
        -   Top 10 Groups
        -   Average Group Size
        -   Concurrent Users Heatmap
        -   OS Usage
        -   New Users Created Month Over Month
        -   New Users Created Per Day
        -   Time To First Message
        -   Top 10 Users Who Reacted The Most
        -   Top 10 Users Whose Messages Received The Most Reactions
        -   New Friends Count
        -   Online Frequency Distribution
        -   Active Group Count
        -   Online Users Per Day
        -   User Retention Analysis
        -   Cohort Analysis Of User Abandons
        -   User Abandon Analysis Funnel
        -   User Abandon Analysis
        -   Groups Churn Per Day

## Enhancements

-   None

## Fixes

-   None   
<br/>


# Platform v3.0.10 | 2025-04-10
## New
- None

## Enhancements
- Updated the **webhooks create/update API** to support the `retryOnFailure` parameter. When enabled, failed events will automatically be retried, improving reliability.

## Fixes
- None   
<br/>


# Platform v3.0.1 | 2024-08-07
## New

-   Added token-based file access for better control over access to media files.

## Enhancements

-   Modified the typing indicators behavior to ensure that only five events/second will be delivered to the users thereby conserving network bandwidth.
-   Modified the behavior of the transient message to ensure that only five events/second will be delivered to the users thereby conserving network bandwidth.

## Fixes

-   None   
<br/>









