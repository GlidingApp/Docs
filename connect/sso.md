# Single Sign-On (SSO)

## Overview

**Single Sign-On** lets members sign in on a club website or app with their GlidingApp account. The member is sent to the GlidingApp of the club, signs in there, and returns to the website. The website receives the member's data, but never the password.

Each club runs its own SSO server, based on the OpenID Connect standard. Club websites can use standard OpenID Connect libraries and plugins (for example Auth.js, Passport or WordPress OpenID Connect plugins). The club admin registers each website or app as an **application** and decides which data it receives and which groups may sign in.

To retrieve club data without a member signing in, use the [API](/pages/connect/api.md).

## Core Concepts

### 1. Sign-in flow

1. The member selects "Login with GlidingApp" on the club website.
2. The website redirects the member to the GlidingApp of the club.
3. The member signs in (if not signed in already) and approves the data that is shared. This is only asked the first time, or when the application requests extra data.
4. The GlidingApp redirects the member back to the website with a one-time code.
5. The website exchanges the code for tokens at the token endpoint.
6. The website reads the member data from the `id_token` or the user info endpoint.

### 2. Discovery URL

The **discovery URL** describes the SSO server of the club: endpoints, supported scopes and the key used to sign tokens. OpenID Connect libraries only need this address, the client ID and (for server websites) the client secret.

```
https://admin.zweef.app/club/<club>/sso/.well-known/openid-configuration
```

The address is shown in **Admin** → **Club data** → **SSO**. The page `/sso_test` in the GlidingApp shows the content of the document and runs a complete test sign-in.

### 3. Application types

| Type | Use for | Client secret |
|---|---|---|
| **Website (server)** | Websites with their own server, such as WordPress, Django or Next.js server-side | Yes, kept on the server |
| **App or browser (SPA)** | Single-page apps and mobile apps that run fully on the member's device | No, protected with PKCE |

A client secret must never be placed in browser code. The secret is shown once when the application is created or when a new secret is made. Applications using PKCE create a one-time key at every sign-in, which replaces the secret.

### 4. Application settings

| Parameter | Description | Example |
|---|---|---|
| **Name** | Shown to the member on the approval screen | "Club website" |
| **Description** | Optional text on the approval screen | "Members area" |
| **Type** | Website (server) or App or browser (SPA), fixed after creation | Website (server) |
| **Redirect URLs** | Addresses the member may be returned to, one per line. Must match exactly. | `https://www.myclub.nl/auth/callback` |
| **Allowed origins** | Browser addresses allowed to call the token endpoint (SPA only) | `https://www.myclub.nl` |
| **Data to share** | Scopes the application may request | profile, email, groups |
| **Allowed groups** | Only members of these groups may sign in. Empty allows all members. | "Instructors" |
| **Own application** | Skips the approval screen for applications of the club itself | Off |
| **Show as link in the menu** | Adds a link to the website in the menu of the GlidingApp, with a menu title and the address of the website | "Club page", `https://www.clubspecificpage.com` |

### 5. Data scopes

The application requests scopes at sign-in. It only receives scopes that are enabled in the application settings, and only data of scopes the member approved.

| Scope | Data returned |
|---|---|
| `openid` | Unique member identifier. Always included. |
| `profile` | Name, first name, last name, language, member UUID |
| `email` | Email address |
| `groups` | Names of the groups the member belongs to |
| `membership` | Membership type, member number, home club |
| `currency` | Currency status, number of launches and hours, date of last flight |

Share only what the website needs. The `membership` and `currency` scopes contain operational data and should be limited to applications of the club.

### 6. Returned data

| Claim | Scope | Description |
|---|---|---|
| `sub` | `openid` | Unique member identifier, stable per club |
| `uuid`, `name`, `given_name`, `family_name`, `locale` | `profile` | Member UUID, name and language |
| `email` | `email` | Email address |
| `groups` | `groups` | List of group names |
| `membership_type`, `member_number`, `home_club` | `membership` | Membership details |
| `currency` | `currency` | Object with status, tag, starts, hours and last flight date |

### 7. Group restriction

Access is limited to the allowed groups of the application. The check runs at sign-in, when the code is exchanged, and when tokens are refreshed. A member that is removed from a group, or deactivated, loses access without the website needing to change.

A member outside the allowed groups sees a "no access" message and returns to the website with an `access_denied` error.

### 8. Approval screen

The first time a member signs in on an application, the GlidingApp shows which data is shared and asks approval. The approval is remembered per application. The screen is skipped when:

- the application is marked as **own application**, or
- the member approved the same scopes before.

### 9. Endpoints and token lifetime

All endpoints are below `https://admin.zweef.app/club/<club>/sso/`.

| Endpoint | Path |
|---|---|
| Discovery | `.well-known/openid-configuration` |
| Token | `token/` |
| User info | `userinfo/` |
| Signing keys | `jwks.json` |
| Revoke | `revoke/` |

| Item | Validity |
|---|---|
| One-time code | 60 seconds |
| Access token and `id_token` | 10 minutes |
| Refresh token | 30 days |

PKCE (method `S256`) is required for apps of type "App or browser" and recommended for all applications. Tokens are signed with RS256. Verify the `id_token` with the keys at the signing keys endpoint, and check that the issuer and audience match the club and the client ID.

### Test the sign-in

**What:** Runs a complete sign-in and shows the data the website receives.  
**When:** After adding an application, to check redirect URLs, scopes and group restrictions.  
**Permission:** Any member

**How:**
1. Add an application of type "App or browser (SPA)" with the redirect URL shown on the `/sso_test` page.
2. Open `/sso_test`, enter the client ID and the scopes to request.
3. Select **Login here** and approve the data.
4. Review the response of each step on the page.
