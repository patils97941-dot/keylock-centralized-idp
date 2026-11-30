# Centralized Identity Provider with Keycloak (Zero Trust Architecture)

## Overview
This project implements a centralized Identity Provider (IdP) using **Keycloak** running in Docker to enforce Zero Trust authentication, group-based access claims via OpenID Connect (OIDC), and mandatory Multi-Factor Authentication (TOTP).

## Architecture & Setup
1. **Keycloak Deployment (Docker):**
   ```bash
   docker run -d --name keycloak -p 8080:8080 \
     -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
     -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
     quay.io/keycloak/keycloak:latest start-dev
   ```
2. **Realm Isolation:** Created an isolated `zerotrust` realm (keeping administrative accounts strictly in `master`).
3. **Groups & Users:**
   - Groups: `engineers`, `Admins`
   - Users: `alice` (assigned to `engineers`), `bob` (assigned to `Admins`)
4. **Confidential OIDC Client & Group Mapper:**
   - Registered `zt-app` with **Client authentication ON**, **Standard flow ON**, **Direct access grants OFF**, and exact redirect URI `https://localhost/oauth2/callback`.
   - Configured a **Group Membership** protocol mapper (`Token Claim Name: groups`, `Full group path: OFF`) included in both ID and Access tokens.
5. **Multi-Factor Authentication (MFA):**
   - Enabled **Configure OTP** and set it as a **Default Action** under Authentication Required Actions.

## Validation & Test Results

| Test Case | Verification | Status |
| :--- | :--- | :--- |
| Realm Discovery Endpoint | `http://localhost:8080/realms/zerotrust/.well-known/openid-configuration` returned valid OIDC metadata | Pass |
| User Login + OTP Enrollment | `alice` prompted to enroll TOTP authenticator upon login | Pass |
| Group Claim & Full Path OFF | Decoded JWT contains `"groups": ["engineers"]` with no leading `/` | Pass |
| Confidential Client Enforcement | Unauthenticated/invalid requests rejected without issuing tokens | Pass |
