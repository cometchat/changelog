# Management API v1.9.0 | 2026-11-30
## New
- Introduced organization management and access control, including centralized app management, team-based access, email domain verification, and single sign-on (SSO) support.

## Enhancements
- None

## Fixes
- None
<br/>

# Management API v1.8.0 | 2026-11-19
## New
- Added support for the Analyst and Billing dashboard roles, enabling users with these roles to access their respective dashboards.

## Enhancements
- None

## Fixes
- None
<br/>

# Management API v1.7.0 | 2026-10-12
## New
- Added APIs to support Audit Logs in the Dashboard.

## Enhancements
- None.

## Fixes
- None
<br/>

# Management API v1.6.0 | 2026-07-22
## New
- New apps now come pre-enabled with extensions and advanced search for a faster onboarding experience.

## Enhancements
- Google and GitHub login has been enhanced with additional PKCE and state security safeguards.

## Fixes
- None
<br/>

# Management API v1.5.0 | 2026-06-10
## New
- Introduced Agentic pricing, enabling customers to integrate AI Agents with pricing tailored to agent-based use cases.

## Enhancements
- None

## Fixes
- None
<br/>

# Management API v1.4.0 | 2026-04-20
## New
- Added support for authentication in AI-powered terminal environments, including Cursor and Claude. This skill allows users to sign in, sign up, and manage apps directly from the terminal with functionality similar to the dashboard.
  
## Enhancements
- None

## Fixes
- None
<br/>

# Management API v1.3.19 | 2026-03-10
## New
- None

## Enhancements
- Upgraded the platform version to improve overall stability and reliability. As part of this upgrade, users currently logged in to the dashboard will be automatically logged out and will need to log in again.

## Fixes
- None
<br/>

# Management API v1.3.18 | 2026-01-01
## New
- None

## Enhancements
- None

## Fixes
- Fixed an issue that prevented collaborators from accepting app invitations when logging in with Google or GitHub.
<br/>

# Management API v1.3.17 | 2025-12-08
## New
- None

## Enhancements
- None

## Fixes
- Resolved an issue that prevented users with the moderator role from accessing legacy moderation extensions.
<br/>

# Management API v1.3.16 | 2025-09-26
## New
- None

## Enhancements
- None

## Fixes
- Improved GitHub OAuth login reliability: The system now falls back to the GitHub username when the user's display name is not set, ensuring consistent user identification during authentication.
<br/>

# Management API v1.3.15 | 2025-07-25
## New
- Introduced API support for signing in to the dashboard using Google and GitHub.

## Enhancements
- None

## Fixes
- None
<br/>

# Management API v1.3.14 | 2025-06-12
## New
- None

## Enhancements
- None

## Fixes
- Added a restriction for multi-tenant customers on the Build plan to limit app creation to a maximum of 10 apps.
<br/>


# Management API v1.3.13 | 2025-05-13
## New
- None

## Enhancements
- Introduced support for marking extensions as "Legacy" or "End of Life" to improve extension lifecycle management.

## Fixes
- Added correct error responses for requests to non-existent extension settings endpoints, ensuring they return a 404 status as expected.
<br/>


# Management API v1.3.12 | 2025-04-22
## New
- None

## Enhancements
- None

## Fixes
- Resolved an issue where retrieving extension settings via multi-tenant APIs returned a 404 error when using an alternate management domain.
- Added the `Strict-Transport-Security` header to enhance security, addressing feedback from a vulnerability assessment report.
<br/>


# Management API v1.3.11 | 2025-04-10
## New
- None

## Enhancements
- None

## Fixes
- Fixed an issue with the webhook creation wrapper that caused unexpected behavior when called immediately after app creation.   
<br/>


# Management API v1.3.10 | 2025-02-25
## New
- None

## Enhancements
- None

## Fixes
- Resolved an issue where two-factor authentication (2FA) was disabled due to an email delivery problem. The email issue has been fixed, and 2FA has been reenabled to ensure continued account security.   
<br/>


# Management API v1.3.9 | 2025-02-25
## New

- None

## Enhancements

- None

## Fixes

- Temporarily disabled MFA due to email provider issues.   
<br/>


# Management API v1.3.8 | 2025-01-20
## New

- Added Two-Factor Authentication (2FA) for enhanced security during customer login.

## Enhancements

- None

## Fixes

- None   
<br/>


# Management API v1.3.7 | 2024-12-26
## New

- Implemented an endpoint to retrieve usage data across apps in a multi-tenancy setup. 
More details regarding the endpoint - https://api-explorer.cometchat.com/reference/fetch-multi-tenant-usage

## Enhancements

- None

## Fixes

- None   
<br/>


# Management API v1.3.6 | 2024-08-24
## New

- None

## Enhancements

- Removed the option to apply coupons when subscribing to an annual plan, as the plan will now automatically be created with the discounted amount.

## Fixes

- Handled the plan update for the app during subscription reactivation for the annual plans.   
<br/>


# Management API v1.3.4 | 2024-08-07
## New

-   None

## Enhancements

-   None

## Fixes

-   Fixed the list invoices API for apps with annual subscriptions.
   
<br/>


# Management API v1.3.3 | 2024-08-07
## New

-   Added a new API to retrieve a list of apps to archive.

## Enhancements

-   None

## Fixes

-   None   
<br/>


# Management API v1.3.2 | 2024-08-07
## New

-   None.

## Enhancements

-   None.

## Fixes

-   Corrected the list apps API that fetches the apps to be archived & deleted.   
<br/>


# Management API v1.3.1 | 2024-08-07
## New

-   Added new APIs for the advanced moderation service.

## Enhancements

-   Restricted the ability to disable token-based file access once enabled.

## Fixes

-   None
   
<br/>




