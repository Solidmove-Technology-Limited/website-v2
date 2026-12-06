# Website V2 → Pyramide Integration

## Scope
This change connects the Website V2 app page to Pyramide's existing identity and wallet API contracts. It does not connect OSA chat, payments, or transaction execution.

## API contract verified from Pyramide source
- `POST /login` accepts `{ "email": "...", "password": "..." }` and returns `access_token`, `refresh_token`, `token_type`, and `expires_in`.
- `GET /auth/me` requires a bearer access token and returns `id`, `username`, and `email`.
- `POST /refresh` accepts `{ "refresh_token": "..." }` and returns a rotated token pair.
- `GET /wallet/me` requires a bearer access token and returns `currency`, `available`, `pending`, `ledger`, `status`, and `minor_units: true`.
- Wallet balances are integer minor units. The app converts the available balance from minor to major units for display.

## Deployment configuration required
1. Deploy the Pyramide repository using its Render blueprint or the organization's chosen host.
2. Confirm the actual HTTPS service URL from the hosting dashboard. Do not guess the hostname.
3. Set the `pyramide-api-base` meta tag in `solidmove-app.html` to that verified base URL (no trailing slash).
4. Set Pyramide's `DPY_ALLOWED_ORIGINS` environment variable to the exact production Website V2 origin(s), comma-separated. Do not use `*`.
5. Confirm `PYRAMIDE_SECRET_KEY` and `DATABASE_URL` are configured in the Pyramide deployment.
6. Verify `/health/config`, login, `/auth/me`, and `/wallet/me` from the deployed website origin.

## Security and behavior notes
- Access and refresh tokens are held in `sessionStorage`, not persistent `localStorage`.
- The app obtains the user profile from `/auth/me`; it does not expect a user object in the login response.
- The app attempts token refresh after an expired access token.
- User chat text is inserted with `textContent`, not HTML interpolation.
- Pyramide currently has no logout/token-revocation endpoint. Logout clears this browser session only; existing JWTs remain valid until expiry.
- OSA chat remains explicitly marked as not connected. No fake AI request is sent.
- No wallet transfer, payment, or transaction action is implemented by this integration.

## Verification status
Source-level contract alignment is implemented. Live integration testing remains blocked until the Pyramide deployment URL and CORS allowlist are confirmed.
