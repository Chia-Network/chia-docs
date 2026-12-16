---
title: App Integration (OAuth)
slug: /cloud-wallet/app-integration
---

This guide shows how to register an application with the Chia Cloud Wallet, how a user connects it to their account, and how the application signs in with OAuth 2.0. It also shows how users review and remove the applications they have connected.

OAuth is for third-party web, desktop and mobile applications that act on a user's behalf with the user's consent. If you are writing a script or service that uses your own account, use an API key instead (`Settings` > `API Keys`). For the full API guide and reference, see the [Cloud Wallet API documentation](https://vault.chia.net/docs).

:::info

OAuth never gives an application more access than the user already has. The user chooses which permissions and which vaults to grant, and every request is still checked against the user's own permissions and plan.

:::

:::warning

Applications that connect through OAuth are built and run by third parties, not by Chia Network. Chia Network reviews an application's registration before it can ask users to connect, but that review is not a security audit, and approval is not an endorsement of the application, its code or the people who run it. Connect only applications you trust, read the permissions on the consent screen before you approve them, and disconnect any application you no longer use (see [Manage connected applications](#manage-connected-applications)).

:::

## Prerequisites

- An active [Chia Cloud Wallet](https://vault.chia.net/) account
- An organization administrator, who registers the application
- An HTTPS redirect URI that your application controls. While developing, or for a desktop or command-line app, you can use HTTP for `localhost` in the forms described under [Register an application](#register-an-application).

## Register an application

An organization administrator registers an application. In `Settings`, the `OAuth Apps` tab lists the applications connected to your account. For accounts where app registration is available, organization administrators also see a switch at the top of the tab between `Connected to You` and `Built by Your Organization`.

1. Log in to your [Chia Cloud Wallet](https://vault.chia.net/) account.

2. Open `Settings`, select the `OAuth Apps` tab and then `Built by Your Organization`.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/app-integration-01_oauth-apps-empty_light.png" alt="OAuth Apps tab on Built by Your Organization listing a registered app, with the Create App button at the top right" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/app-integration-01_oauth-apps-empty_dark.png" alt="OAuth Apps tab on Built by Your Organization listing a registered app, with the Create App button at the top right" width="100%" className="theme-image-dark"/>
</div>

3. Select `Create App`.

4. Fill in the form:
   - `Name`: up to 50 characters.
   - `Description`: optional, up to 1,000 characters.
   - `Redirect URIs`: up to 10, each at most 100 characters, unique, without a fragment. Use HTTPS. HTTP is accepted only for `localhost`, written as `http://localhost/path` or `http://localhost:PORT/path` with a port other than `80`. A URI registered without a port lets the app use any port when it is authorized, which suits a desktop or command-line app that listens on a random port. A URI registered with a port must be used with exactly that port. Port `80`, other loopback spellings such as `127.0.0.1` or `[::1]`, and a username or password in the URI are refused. The port rule is enforced by the API when the app is created. Select `Add Redirect URI` for more than one.
   - `Requested Scopes`: select at least one permission that the application may ask users for. See [Choose scopes](#choose-scopes).

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/app-integration-03_create-app-form_light.png" alt="Create OAuth App form with Name, Description, Redirect URIs and Requested Scopes" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/app-integration-03_create-app-form_dark.png" alt="Create OAuth App form with Name, Description, Redirect URIs and Requested Scopes" width="100%" className="theme-image-dark"/>
</div>

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/app-integration-03_create-app-form-scopes_light.png" alt="Create OAuth App form scrolled to the Account, Contacts and General scopes" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/app-integration-03_create-app-form-scopes_dark.png" alt="Create OAuth App form scrolled to the Account, Contacts and General scopes" width="100%" className="theme-image-dark"/>
</div>

5. Select `Create App`. Creating, editing or deleting an app needs a login within the last 15 minutes, so the `Confirm It's You` dialog may ask for your passkey first.

The `OAuth App Created` dialog shows the `Client ID`. Copy it, because your application needs it for every request. The dialog also shows a `Client Secret` once. Public applications sign in with PKCE and do not use the secret, so you do not need it yet.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/app-integration-04_app-created_light.png" alt="OAuth App Created dialog with the pending approval notice, the Client ID and a hidden Client Secret" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/app-integration-04_app-created_dark.png" alt="OAuth App Created dialog with the pending approval notice, the Client ID and a hidden Client Secret" width="100%" className="theme-image-dark"/>
</div>

### Approval

A new app has the status `Pending` and cannot be used to authorize users until Cloud Wallet approves it. The status on the app's card changes to `Approved`, `Rejected`, `Revoked` or `Suspended`. The card shows the reason whenever one is given, including for a suspended app, and the administrator who registered the app receives an email when it is rejected, revoked or suspended.

Approval means Chia Network has reviewed the registration. It does not mean Chia Network has audited the application or vouches for it. You are responsible for your application's security and for how it handles users' data and tokens.

Cloud Wallet can suspend an approved app. While the status is `Suspended`:

- The app cannot start new connections, and its token requests (including refreshes) fail with `invalid_client`.
- Its existing access tokens no longer work, and its refresh tokens are revoked.
- The permissions users granted it are kept.

A suspension can be lifted. The status then returns to `Approved`, the reason disappears from the card, and the administrator who registered the app receives an email. Tokens revoked by the suspension stay revoked, so send each user through the [authorization flow](#authorize-the-user) again. Because their permissions were kept, they are not asked to approve access again. A suspended app can also be revoked, which is permanent.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/app-integration-05_oauth-apps-list_light.png" alt="OAuth Apps tab on Built by Your Organization listing a new app with the Pending status next to an Approved app, each with its client ID and its scope and redirect URI counts" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/app-integration-05_oauth-apps-list_dark.png" alt="OAuth Apps tab on Built by Your Organization listing a new app with the Pending status next to an Approved app, each with its client ID and its scope and redirect URI counts" width="100%" className="theme-image-dark"/>
</div>

While an app is `Pending`, an administrator can select `Edit` to change its details or `Delete` to remove it. Once it has been reviewed, the registration can no longer be changed here. Register a new app instead.

## Choose scopes

A scope is a permission that your application asks the user to grant. Request only the scopes the application needs, separated by spaces when you [authorize the user](#authorize-the-user). The scopes you pick when registering are the ones the application may request later.

The scope catalog is public. Query it for the current list, descriptions and the type of resource each scope applies to:

```graphql
query AvailableOAuthScopes {
  oAuthScopes(first: 100) {
    edges {
      node {
        scope
        description
        resourceType
        resourceGrantNotRequired
      }
    }
  }
}
```

Common scopes:

| Operation                                                                         | Scope                     |
| --------------------------------------------------------------------------------- | ------------------------- |
| Read vaults, balances, transactions and signature requests                        | `wallet.read`             |
| Read a vault's NFTs                                                               | `nft.read`                |
| Read a vault's offers                                                             | `offer.read`              |
| `deriveVaultAddress`, `resendSignatureRequest`                                    | `wallet.write`            |
| `createTransaction`, `clawBackTransaction`, `finalizeTransaction`, `transferNfts` | `transfer.create`         |
| `deleteTransaction`                                                               | `transfer.delete`         |
| `signSignatureRequest`                                                            | `wallet.sign`             |
| `submitSignatureRequest`                                                          | `signatureRequest.submit` |
| `createOffer`                                                                     | `offer.create`            |
| `addOffer`, `takeOffer`                                                           | `offer.accept`            |
| `cancelOffer`                                                                     | `offer.cancel`            |
| `bulkMintNfts`                                                                    | `nft.create`              |

When a scope applies to vaults or another resource type, the consent screen asks the user which resources to grant it for. Include `offline_access` if your application needs a refresh token. The older `read_vault` and `write_vault` scopes are deprecated, so use the granular scopes in new integrations.

### Signing with a user's token

`wallet.sign` lets your application call `signSignatureRequest` only for vaults the user can already sign for, which means the vaults they own. Holding a signer with the same public key as another vault's spend key does not give the user signing access to that vault. When the signature request exists but the user has no signing access to its vault, the mutation fails with a GraphQL error whose `extensions.code` is `UNAUTHORIZED` and whose `extensions.permissionKey` is `wallet.sign`. If the signature request ID does not exist, the error has the same code but no `permissionKey`. Granting `wallet.sign` on the consent screen does not change this, because consent never adds access the user does not have.

## Authorize the user

OAuth uses the authorization code flow with PKCE (`S256`). The endpoints are on the same host as the GraphQL API. The examples use testnet, so replace `api.vault.chiatest.net` with `api.vault.chia.net` for mainnet.

| Purpose                    | Method and path                  |
| -------------------------- | -------------------------------- |
| Authorization              | `GET /api/auth/oauth2/authorize` |
| Token exchange and refresh | `POST /api/auth/oauth2/token`    |
| Token revocation           | `POST /api/auth/oauth2/revoke`   |
| GraphQL                    | `POST /graphql`                  |

The short paths `/authorize`, `/token` and `/revoke` on the same host also work, and the curl examples below use them.

OAuth libraries that read server metadata can use `/api/auth/.well-known/oauth-authorization-server` on the same host. The issuer is `https://<host>/api/auth`, which is also the `iss` parameter on the callback.

### Redirect to the authorization endpoint

Generate a random `state` value and a PKCE code verifier, and keep both until the callback. The `S256` challenge is `base64url(sha256(code_verifier))` without padding. A verifier is 43 to 128 characters from the unreserved URI character set.

```js
import { createHash, randomBytes, randomUUID } from "node:crypto";

const clientId = process.env.CHIA_OAUTH_CLIENT_ID;
const redirectUri = process.env.CHIA_OAUTH_REDIRECT_URI;
const state = randomUUID();
const codeVerifier = randomBytes(48).toString("base64url");
const codeChallenge = createHash("sha256")
  .update(codeVerifier)
  .digest("base64url");

const authorizeUrl = new URL(
  "https://api.vault.chiatest.net/api/auth/oauth2/authorize",
);
authorizeUrl.searchParams.set("client_id", clientId);
authorizeUrl.searchParams.set("redirect_uri", redirectUri);
authorizeUrl.searchParams.set("response_type", "code");
authorizeUrl.searchParams.set("scope", "wallet.read offline_access");
authorizeUrl.searchParams.set("state", state);
authorizeUrl.searchParams.set("code_challenge", codeChallenge);
authorizeUrl.searchParams.set("code_challenge_method", "S256");

// Store state and codeVerifier in the user's server-side session before redirecting.
console.log(authorizeUrl.toString());
```

Send the user's browser to that URL. The `redirect_uri` must exactly match one of the redirect URIs you registered. The one exception is a `localhost` URI registered without a port: it matches any port, as RFC 8252 recommends for native apps, so an app registered with `http://localhost/callback` can listen on a random port and send `http://localhost:54321/callback`. The scheme, host, path and query must still match, and a `localhost` URI registered with a port matches only that port. The user logs in to Cloud Wallet if needed, reviews the permissions on the consent screen, and chooses which vaults to grant them for.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/app-integration-06_consent_light.png" alt="Consent screen titled Connection Request from the application, with Applies To set to one selected vault, Wallet Read and Offline Access" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/app-integration-06_consent_dark.png" alt="Consent screen titled Connection Request from the application, with Applies To set to one selected vault, Wallet Read and Offline Access" width="100%" className="theme-image-dark"/>
</div>

### Handle the callback

When Cloud Wallet redirects back to your application:

1. Reject the response if `state` does not exactly match the stored value.

2. If the response has an `error` parameter, handle it instead of looking for a code.

3. Exchange the authorization `code` immediately. A code can be used only once. Send the same `redirect_uri` as in the authorization request, including the port your app chose if it used a `localhost` URI registered without one.

```sh
curl https://api.vault.chiatest.net/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=authorization_code' \
  --data-urlencode 'client_id=<client_id>' \
  --data-urlencode 'code=<authorization_code>' \
  --data-urlencode 'redirect_uri=<registered_redirect_uri>' \
  --data-urlencode 'code_verifier=<pkce_verifier>'
```

The JSON response contains `access_token` and `token_type`. When present, `expires_in` tells you when to renew. A grant that includes `offline_access` also returns a `refresh_token`. The `scope` value, when present, lists the scopes granted to the token.

### Call the API

Send the access token as a bearer token:

```sh
curl https://api.vault.chiatest.net/graphql \
  -H 'Authorization: Bearer <access_token>' \
  -H 'Content-Type: application/json' \
  --data '{"query":"query CurrentUser { viewer { id } }"}'
```

Send only one authentication method per request. A request that combines a bearer token with a session cookie or an API-key signature is rejected.

For the available operations, pagination and error handling, see the [Cloud Wallet API documentation](https://vault.chia.net/docs).

## Refresh and revoke tokens

If the user granted `offline_access`, exchange the refresh token for a new access token:

```sh
curl https://api.vault.chiatest.net/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=refresh_token' \
  --data-urlencode 'client_id=<client_id>' \
  --data-urlencode 'refresh_token=<refresh_token>'
```

A successful refresh rotates the refresh token. Store the new access token and refresh token together, and discard the old refresh token.

When the user disconnects your application, revoke the token:

```sh
curl https://api.vault.chiatest.net/revoke \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'client_id=<client_id>' \
  --data-urlencode 'token=<access_or_refresh_token>'
```

Revoking a refresh token also stops future refreshes. Treat a rejected refresh as a disconnected authorization and send the user through the authorization flow again. A refresh also fails while your app is suspended (see [Approval](#approval)).

## Handle errors

Authorization errors redirect to your registered callback with an `error` parameter and sometimes `error_description`. Token endpoint errors return a non-2xx JSON response with the same fields. Handle `invalid_request`, `invalid_client`, `invalid_grant`, `invalid_scope` and `invalid_target`, and do not show the descriptions to untrusted users. An `invalid_grant` on a code exchange or refresh means you must start a new authorization. An `invalid_client` with the description `client is not approved` means your app's status is not `Approved`: it is still pending, or it has been rejected, revoked or suspended. Check the app's card on the `OAuth Apps` tab (see [Approval](#approval)).

## Restrictions

- Public clients use PKCE and do not send a client secret. Never put a confidential secret in browser, desktop or mobile code.
- OAuth access tokens work for GraphQL over HTTP. GraphQL subscriptions are not available to OAuth sessions, because the WebSocket handshake rejects them.
- A token can only call operations that support OAuth, and only for the scopes and vaults the user consented to.
- `signSignatureRequest` works only for vaults the user owns. See [Signing with a user's token](#signing-with-a-users-token).
- Account security and connected-application management operations can require a direct user session and reject delegated OAuth access. These include the operations that ask a logged-in user to confirm it's them (see `Why does the Cloud Wallet ask me to Confirm It's You?` in the [FAQ](/cloud-wallet/faq)). An OAuth session never gets that prompt; where an operation is closed to OAuth, the request is refused.

## Manage connected applications

Users stay in control of what they have connected. Connected applications are run by third parties, so review this list from time to time and disconnect anything you don't recognize or no longer use.

1. Open `Settings` and select the `OAuth Apps` tab. It lists every application the user has connected, with a summary of what each can do and when it was connected. If nothing is connected, the tab says so. An organization administrator finds this list under `Connected to You`.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/app-integration-02_applications-empty_light.png" alt="OAuth Apps tab with no applications connected to the account" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/app-integration-02_applications-empty_dark.png" alt="OAuth Apps tab with no applications connected to the account" width="100%" className="theme-image-dark"/>
</div>

2. Select an application to open its details. `Access by Resource` lists the permissions it holds, grouped by resource type.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/app-integration-07_application-details_light.png" alt="Details page of a connected application with Access by Resource, the Applies To selection, unsaved changes with Save, and Not Granted permissions" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/app-integration-07_application-details_dark.png" alt="Details page of a connected application with Access by Resource, the Applies To selection, unsaved changes with Save, and Not Granted permissions" width="100%" className="theme-image-dark"/>
</div>

3. To change which vaults a permission applies to, adjust the selection and select `Save`. To remove a permission, revoke it. A revoke takes effect immediately, including for any session the application has open.

4. To remove the application entirely, select `Disconnect` and confirm. The application loses every permission and can be connected again from the application itself.

Revoking a permission or disconnecting an application needs a login within the last 15 minutes. Otherwise the `Confirm It's You` dialog asks for your passkey first. Logging out a session from `Settings` > `Security` also disconnects the applications connected from it. See `Logging in and account security` in the [FAQ](/cloud-wallet/faq).

Permissions the application can ask for but does not currently hold are listed under `Not Granted`. To grant one, including one that was revoked, connect the application again and it will ask.

An application connected before per-resource permissions were available shows a `Legacy` badge and can only be managed as a whole.

Cloud Wallet can suspend an application. A suspended application stays in your list with the permissions you granted, but it cannot use them, so it stops working until Cloud Wallet lifts the suspension. After that you may need to connect it again from the application, but you are not asked to approve its access again. You can disconnect it at any time, suspended or not.
