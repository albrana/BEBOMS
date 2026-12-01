# BEBOMS Security and Multi-Tenant Architecture

## 1. Security Objectives

BEBOMS is a multi-tenant application. Its security model must ensure that:

- Each client can access only its own business data.
- Users can perform only the operations permitted by their assigned privileges.
- Administrative functions are restricted to authorized users.
- Database session context is correctly established and cleared.
- Security changes do not weaken tenant isolation or application authorization.

Security is a fundamental part of every BEBOMS development task.

## 2. Authentication

The APEX application uses Oracle APEX Accounts authentication.

The application defines an authentication scheme named `Application Express Accounts`, implemented using `NATIVE_APEX_ACCOUNTS`.

After authentication, the application executes a post-authentication process named `set_session`.

This process calls:

- `FB_CTX_PKG.GET_CLIENT_ID`
- `FB_CTX_PKG.SET_SESSION_CTX`

These functions establish the client context for the authenticated application user.

Do not bypass or replace this process without understanding its effect on tenant isolation.

## 3. Tenant Isolation

BEBOMS uses Oracle Virtual Private Database (VPD) to isolate client data.

Important principles:

- Business records are generally associated with a `CLIENT_ID`.
- Database session context identifies the active client.
- VPD policies restrict access to data according to that context.
- Application logic may also enforce client-specific restrictions.

The package `FB_CTX_PKG` is responsible for client-context operations.

Known functions include:

- `GET_CLIENT_ID`: Resolves the client associated with the application user.
- `SET_SESSION_CTX`: Establishes the database session context.
- `CLEAR_SESSION`: Clears session context during teardown.

The APEX application uses `FB_CTX_PKG.CLEAR_SESSION` as its VPD teardown code.

Do not assume that an application-level CLIENT_ID item alone provides security. Database enforcement and session context are essential.

## 4. Authorization

The APEX application defines five principal authorization schemes:

| Authorization Scheme | Purpose |
|---|---|
| access control - administrator | Administrative access |
| access control - edit | Editing privileges |
| access control - order entry | Order-entry privileges |
| access control - sys admin | System-administrator privileges |
| access control - view | Viewing privileges |

These schemes use:

- `COMPONENT_AUTHORIZATION_PKG.BUILD_ADD_ON_COMPONENTS`
- `COMPONENT_AUTHORIZATION_PKG.COMPONENT_AUTHORIZED`
- `APEX_ACCESS_SETUP`
- `APEX_ACCESS_CONTROL`

The authorization schemes consider the application mode and the user's assigned privileges.

Known privilege names include:

- `VIEW`
- `ORDER_ENTRY`
- `EDIT`
- `ADMIN`
- `SYS_ADMIN`

The authorization logic also considers application modes such as:

- `RESTRICTED`
- `PUBLIC_RESTRICTED`
- `ADMIN_ONLY`

The schemes use `BY_COMPONENT` caching.

The exact authorization logic should be examined before changing privileges, application modes, or component access.

## 5. Component-Level Authorization

BEBOMS supports component-level authorization for optional functionality and add-on modules.

`COMPONENT_AUTHORIZATION_PKG` and `DISPLAY_COMPONENT` are important parts of this functionality.

A user may have general application access without necessarily having access to every optional component.

When modifying an APEX page, process, button, navigation entry, or other component:

- Check its existing authorization scheme.
- Check any component-availability conditions.
- Preserve existing module restrictions unless a change is explicitly requested.

Do not assume that hiding a navigation entry is sufficient to secure an application function.

## 6. Application Security Settings

The inspected APEX export identifies these settings:

- Page protection enabled.
- Checksum function: `SH1`.
- Old checksums not accepted.
- Maximum session length: 28,800 seconds (8 hours).
- Idle session timeout: 7,200 seconds (2 hours).
- Rejoin existing sessions: `P`.
- Deep linking enabled.
- Browser cache disabled.
- Browser frame setting: `D`.
- Referrer policy: `no-referrer`.

These are documented export settings, not recommendations to change them.

Review the current application settings before modifying security behavior.

## 7. Database and Application Security Guidelines

When developing or troubleshooting BEBOMS:

1. Never expose production credentials in source code, documentation, or AI prompts.
2. Preserve the existing VPD implementation.
3. Do not bypass client-context establishment.
4. Do not assume CLIENT_ID filtering in an APEX query replaces VPD.
5. Verify authorization schemes on affected pages and components.
6. Consider both database-level and application-level access controls.
7. Avoid weakening page protection, session security, or checksum requirements.
8. Test client isolation carefully in the development environment.
9. Do not make production security changes without explicit approval.

## 8. Investigation Requirements

The following areas have been identified but their complete implementations have not yet been examined:

- VPD policy definitions and predicate functions.
- `FB_CTX_PKG` package implementation.
- `COMPONENT_AUTHORIZATION_PKG` package implementation.
- Exact page-level authorization assignments.
- All component-level authorization conditions.

When a task involves one of these areas, inspect the relevant implementation before proposing or making changes.

## 9. Security Documentation Status

This document records the security architecture identified so far.

It is not a complete security audit or proof that every database object and APEX component is correctly protected.