# Webhook Router

An ASP.NET Core and React application for managing tenant-specific webhook routes. Each route can publish to any Azure Service Bus namespace and topic or queue, and successful messages are shown in a live SignalR event inspector.

## Features

- Create, edit, delete, enable, and disable tenants.
- Create, edit, delete, enable, and disable topic routes within each tenant.
- Map every route to any Azure Service Bus namespace and topic or queue.
- Select managed identity or connection-string authentication per topic route.
- Persist configuration with EF Core and SQL Server.
- Sign in with Google or configured Microsoft accounts, exchange the provider ID token for an application JWT, and use the application JWT for API and SignalR access.
- Isolate tenants, configuration, event history, and live events by application user.

## Local setup

Requirements: .NET 11 SDK (use the latest servicing release), Node.js 24, and SQL Server LocalDB (or another local SQL Server instance).

The development database connection is in `backend/WebhookRouter/appsettings.Development.json`. Override it with `ConnectionStrings__DefaultConnection` if LocalDB is not available.

Create a Google OAuth web client and register this authorized redirect URI:

```text
http://localhost:5173/
```

Configure the same public Google client ID in the API and UI. The redirect URI defaults to the current UI page, or it can be set explicitly:

```powershell
dotnet user-secrets set "Authentication:Google:ClientId" "<client-id>" --project backend/WebhookRouter
$env:VITE_GOOGLE_CLIENT_ID = "<client-id>"
$env:VITE_GOOGLE_REDIRECT_URI = "http://localhost:5173/"
# Generate once and retain securely; reuse the same key across restarts/instances.
$jwtBytes = New-Object byte[] 32
$jwtRng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$jwtRng.GetBytes($jwtBytes)
$jwtRng.Dispose()
$env:Authentication__Jwt__SigningKey = [Convert]::ToBase64String($jwtBytes)
```

The custom login button starts Google's full-page OpenID Connect redirect flow. The UI validates the redirect state and token nonce and removes the fragment from browser history. It sends the Google ID token only to `POST /api/auth/exchange/google` in the `Authorization: Bearer` header. That endpoint validates Google's signature, issuer, lifetime, audience, and verified email, then links or creates the application account and returns `{ accessToken, tokenType, expiresAt }`. Preconfigured profiles and roles are preserved.

Only the returned application JWT is stored in sessionStorage and used for subsequent API calls and SignalR. Its `sub` is the database-generated `Users.Id`, never the Google ID. Signature, issuer, audience, token type, and expiry are checked, and each authenticated request also checks the current enabled status, security stamp, and roles in SQL. Google tokens cannot authorize regular API/hub access, and application JWTs cannot be used at the Google exchange endpoint. Future providers can add their own validated exchange endpoint and use the same `JwtSessionService` without changing API bearer authentication.

Sessions last 60 minutes by default (`Authentication__Jwt__LifetimeMinutes`, allowed range 5–120). There is no refresh token yet: the user signs in again after expiry. Sign-out clears the browser token; it does not revoke a copied token, which remains usable until expiry, account disablement, or a security-stamp change. Rotating the signing key invalidates all issued sessions. Existing Google bearer sessions require signing in again after this upgrade. Treat application tokens as credentials and protect against XSS.

Configure the namespace, destination type, entity name, and authentication method for each topic route in the UI. For managed identity, Azure CLI or Visual Studio credentials are also considered locally by `DefaultAzureCredential`. The identity needs the **Azure Service Bus Data Sender** role on the destination namespace, topic, or queue. Destination entities must already exist; this app configures routes but does not provision Service Bus resources.

Connection strings are stored in SQL Server so the API can publish, but are never returned by its management endpoints. Protect database access and use narrowly scoped Service Bus credentials.

Start the API and frontend:

```powershell
dotnet run --project backend/WebhookRouter
```

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. EF Core applies database migrations when the API starts.

## Microsoft sign-in

Microsoft sign-in is optional and uses MSAL's authorization-code flow with PKCE. Configure a Microsoft Entra **app registration** for the specific directory you trust (work/school accounts in that directory, including permitted guests). This version does not accept arbitrary `common`/`organizations` tenants. Your administrator must provide the registration if you cannot create one; the GitHub deployment managed identity is not a login app registration.

In the registration, add the **Single-page application** platform with `http://localhost:5173/` and your exact deployed frontend URL including `/`. Do not enable implicit grants or create a client secret for the SPA. Configure the optional `email` ID-token claim under Token configuration so new accounts can be created. Missing email is rejected for new accounts rather than treating `preferred_username` as a verified email.

Set matching environment values (do not commit real identifiers):

```text
Authentication__Microsoft__ClientId=<app-registration-client-id>
Authentication__Microsoft__TenantId=<directory-tenant-guid>
VITE_MICROSOFT_CLIENT_ID=<same-client-id>
VITE_MICROSOFT_TENANT_ID=<same-tenant-guid>
VITE_MICROSOFT_REDIRECT_URI=http://localhost:5173/
```

The Microsoft button appears when both frontend IDs are configured. The backend exposes `POST /api/auth/exchange/microsoft` only when both backend IDs are configured; it validates Microsoft's signature, exact tenant issuer, audience, lifetime, and user ID-token claims before issuing the same internal JWT used after Google login. Microsoft identities are keyed by `tid` + `oid` in Identity `UserLogins`, while application ownership still uses the database user ID. Microsoft roles never grant application roles; new accounts receive User.

Microsoft emails are not used to merge accounts or inherit preconfigured permissions. If the email already exists, sign in using the existing provider and choose **Profile → Connect Microsoft account**. Linking requires both a valid application JWT and a validated Microsoft ID token (`POST /api/auth/link/microsoft`, with the latter in `X-Microsoft-Id-Token`). It preserves the existing profile, email, user ID, tenants, and roles, and rejects identities already attached elsewhere. A precreated account must first be accessed through its existing supported sign-in method before connecting Microsoft; admin binding by Microsoft object ID is not implemented.

MSAL handles state, nonce, and PKCE; only the application JWT is used for API/SignalR access. MSAL's temporary provider cache is cleared after exchange. Both flows use full-page redirects (no popup/iframe bridge is needed). App sign-out does not sign out the Microsoft browser SSO session; the next login shows the account picker. Google sign-in also refuses to merge an already-linked Microsoft-only account by email; connecting Google to Microsoft-first accounts is not yet implemented.

## User administration

The application currently supports **Global Admin** and **User** roles using ASP.NET Core Identity. New and existing accounts without a role receive User. Tenant Admin is reserved for a future change.

Global Admins can open **Users** to create accounts by email, edit first/last name and phone, assign User and/or Global Admin roles, and enable or disable accounts. Users cannot access these administration endpoints. Administrators cannot disable themselves, remove their own Global Admin role, or disable/demote the last enabled Global Admin. Tenant ownership rules still apply to both roles.

Preconfigured accounts have no password and receive no invitation email. Their first Google login with the matching verified email links to the existing database user ID and preserves configured profile details and roles. Email is set at creation and cannot be changed afterward, even before the first Google login. Unregistered Google users still receive a new User account, as before. Tenant Admin is not yet assignable.

Disabled accounts are rejected on subsequent authenticated API requests, even with an unexpired application token, and receive no new live events. Disabling an account does not disable its public webhook routes; disable tenants/topics separately to stop routing.

To bootstrap an administrator, first sign in once to create the application account, then restart the API with a process-scoped environment variable:

```powershell
$env:BOOTSTRAP_GLOBAL_ADMIN_EMAIL = "<existing-google-login-email>"
dotnet run --project backend/WebhookRouter
# After stopping the setup process, remove the variable before normal startup:
Remove-Item Env:BOOTSTRAP_GLOBAL_ADMIN_EMAIL
```

The role assignment persists in SQL. Never commit the administrator email to configuration files. Refresh the UI after assigning the role. Migrations preserve existing users and enable them by default.

## Activity audit log

Global Admins can view **Activity log**, or choose **View activities** for a user. Searchable Category and Event filters group events into Authentication, Users, Tenants, and Topics. Changing the category clears the selected event. Times are displayed in the browser's local timezone.

Captured events include:

- Password, Google, and Microsoft login successes and rejected API login/exchange requests, including rate-limited requests.
- New password lockouts, password changes/resets, account enabled/disabled, and password-authentication permission changes.
- Tenant and topic creation, updates, enable/disable transitions, and deletion. Deleting a tenant also records each cascaded topic deletion with reason `TenantDeleted` and the tenant's deleted topic count. Unchanged updates/status requests do not add events.

Global Admins can query `GET /api/activity-logs` with these optional filters:

- `category`: `Authentication`, `Users`, `Tenants`, or `Topics`.
- `eventType`: a specific event, such as `LoginSucceeded` or `TenantCreated`.
- `entityType` and `entityId`: exact entity filters; use both to avoid collisions across entity types.
- `userId`: events targeting that User entity or performed by that user.
- `search`: entity name/ID or acting username/user ID.
- `page` and `pageSize`: default to 1 and 25; maximum page size is 100.
- `from` and `to`: optional inclusive timestamp bounds on event time, using ISO 8601 timestamps with `Z` or an explicit UTC offset. Either bound can be omitted. Reversed ranges return HTTP 400. The UI accepts local dates/times (including seconds), converts them to UTC when Search is clicked, and provides Clear dates to remove both bounds.

Filters combine before pagination. Unknown categories or event types return HTTP 400. There are no API update/delete operations for audit records.

`ActivityLogs` stores database-generated GUID IDs (`NEWSEQUENTIALID()`) and UTC timestamps. `EntityType`, `EntityId`, and `EntityName` identify the affected entity; `ActorUserId` and `ActorUsername` identify who performed the action. Names are historical snapshots, and audit references have no cascading foreign keys, so deleting an entity does not erase its history. Failed unauthenticated requests have no actor; unknown accounts and invalid provider tokens are not attributed to an unverified user.

`Metadata` is a C# string containing serialized JSON, returned as a string by the API and stored as `nvarchar(max)` with an `ISJSON` constraint. It defaults to `"{}"`; the UI displays expandable JSON. Topic metadata includes the tenant ID, and route changes include safe before/after snapshots. Service Bus connection strings are never included; credential changes record only a boolean. Never serialize whole requests or entities into metadata. Passwords, hashes, security stamps, tokens, request bodies, raw exceptions, and external provider subject IDs must not be logged. Reasons use fixed internal codes.

Account/password and route audit records are transactional with their changes, including route creation after database-generated IDs are assigned. Login audit records are persisted before response headers; persistence failure prevents token delivery. Database availability is therefore required for login. Attempts on already locked accounts are login failures, not new lockout transitions. Ordinary API calls, existing sessions, Microsoft account linking, and provider-side cancellations/failures that never reach the API are not login events.

Normal startup applies the `AddActivityLogs` migration. Rolling it back drops the audit table and its records. Earlier events cannot be backfilled. There is no automatic retention purge; database administrators should define retention, access controls, backups, and tamper protection. This table alone is not an immutable compliance archive.

## Dependency patches

`backend/WebhookRouter.Patches` centralizes temporary NuGet overrides for vulnerable transitive dependencies. The API references this project so patched versions flow into restore and publish. Keep the advisory and removal condition beside each reference; remove an override once upstream dependencies require a fixed version. Frontend transitive fixes are recorded separately in `frontend/package-lock.json`.

Use the latest .NET 11 servicing SDK/runtime on development and deployment hosts. Package updates do not update the machine's shared .NET runtime.

## Production configuration

See [infra/README.md](infra/README.md) for Azure infrastructure, dev/test parameters, deployment setup, and the frontend/backend CI workflows.

Use environment variables or your hosting platform's secure configuration rather than committing secrets:

```text
ConnectionStrings__DefaultConnection=<Azure SQL connection string>
Authentication__Google__ClientId=<google-client-id>
Authentication__Jwt__SigningKey=<base64-encoded random key, at least 32 decoded bytes>
Authentication__Jwt__Issuer=webhookrouter-production
Authentication__Jwt__Audience=webhookrouter-production-api
Cors__AllowedOrigins__0=https://webhooks.example.com
VITE_GOOGLE_CLIENT_ID=<google-client-id at frontend build time>
VITE_GOOGLE_REDIRECT_URI=https://webhooks.example.com/
```

The default production SQL example uses `Authentication=Active Directory Default`, so the app identity also needs access to the Azure SQL database.

## Webhook endpoint

After creating an enabled tenant and topic route in the UI, send messages to:

```text
POST /tenants/{tenant-id}/topics/{topic-key}
```

Example:

```powershell
Invoke-RestMethod -Method Post `
  -Uri http://localhost:5229/tenants/00000000-0000-0000-0000-000000000000/topics/orders `
  -ContentType application/json `
  -Body '{"orderId":"ORD-1042","status":"paid"}'
```

The API returns `202 Accepted` only after Service Bus accepts the message. Missing routes return `404`, disabled routes return `403`, and Service Bus publishing failures return `502`.
