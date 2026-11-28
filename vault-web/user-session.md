# Vault Web accounts and sessions

This guide describes the Vault Web portal account. Vaultwarden uses a separate
account and master password. Chat encryption keys belong to the browser device
and are described in the [E2EE guide](e2ee/01-basic-ecdh/README.md).

## Account creation and sign-in

- Registration sends the username and password over HTTPS to
  `POST /api/auth/register`. The backend applies the registration policy and
  stores a BCrypt hash of the password.
- Login uses `POST /api/auth/login`. After checking the credentials, the server
  returns an access JWT in the response and issues a Secure, HttpOnly refresh
  cookie. The portal sends the access token in the `Authorization: Bearer`
  header for authenticated API calls.
- The browser currently stores the access token in local storage. Use a trusted
  portal origin and browser profile and keep the frontend and dependencies
  updated.

## Refresh, expiry and logout

The browser calls `POST /api/auth/refresh` with the refresh cookie. The backend
checks the signed token and its stored hash, revokes the used refresh token and
issues a replacement cookie and access token. A replay of a recognized revoked
token is rejected and recorded as a security event. Signing in again replaces
the previous refresh token for that account.

Logging out clears the portal's local sign-in state. The browser calls
`POST /api/auth/refresh/logout` within the refresh cookie's scope. The server
revokes the session identified by that cookie and expires the cookie at the
same path. An already issued access token can remain valid until expiry, while
renewal operations that require the revoked refresh session are denied.

## Signing keys and safe operation

- Configure separate access, refresh and media signing keys as described in the
  [deployment guide](https://github.com/Vault-Web/deploy#1-deploy-stack).
  Coordinate any rotation with services that validate Vault Web access tokens.
- A signing key authenticates a token. Password hashing and browser chat
  encryption use separate mechanisms. Server signing keys cannot recover a
  lost browser chat device key.
- Keep tokens and secrets out of URLs, screenshots and logs when reporting
  login or session problems.

Implementation references: [user controller](https://github.com/Vault-Web/vault-web/blob/main/backend/src/main/java/vaultWeb/controllers/UserController.java),
[refresh token service](https://github.com/Vault-Web/vault-web/blob/main/backend/src/main/java/vaultWeb/services/auth/RefreshTokenService.java),
and [auth service](https://github.com/Vault-Web/vault-web/blob/main/backend/src/main/java/vaultWeb/services/auth/AuthService.java).
