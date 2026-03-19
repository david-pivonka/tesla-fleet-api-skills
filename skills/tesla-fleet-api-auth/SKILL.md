---
name: tesla-fleet-api-auth
description: Use when implementing Tesla Fleet API authentication, generating OAuth tokens, understanding token types (partner, third-party, third-party business), managing scopes, or handling refresh token flows.
---

# Tesla Fleet API Authentication

API endpoints require an authentication token. It must be included as a header:

```
Authorization: Bearer <token>
```

## Token Types

There are three token types meant for different use cases.

1. **[Third-party token](https://developer.tesla.com/docs/fleet-api/authentication/third-party-tokens)**: A token representing a third-party application accessing the API or products on behalf of a person. Examples:
   - A third-party developer building a mobile app or service that interacts with a vehicle or powerwall owned by a person.
   - A hobbyist building an integration with their own Tesla product.

2. **[Partner token](https://developer.tesla.com/docs/fleet-api/authentication/partner-tokens)**: A token representing an application or business. Examples:
   - A business automating interactions with their own fleet of vehicles. Businesses can self-onboard to Tesla for Business by visiting the [self-onboarding page](https://accounts.tesla.com/business/get-started).
   - A developer making configuration changes to their own application.
   - All calls to [Partner Endpoints](https://developer.tesla.com/docs/fleet-api/endpoints/partner-endpoints).

3. **[Third-party for Business token](https://developer.tesla.com/docs/fleet-api/authentication/third-party-business-tokens)**: A token representing a third-party application accessing the API or products on behalf of a business.
   - A developer building a fleet management tool used by a business that owns many vehicles.

## Scopes

Scopes are used to limit API access to only the data an application needs.

| Name | Scope | Description |
| --- | --- | --- |
| Sign in with Tesla | openid | Allow Tesla customers to sign in to the application with their Tesla credentials. |
| Refresh Tokens | offline\_access | Allow getting a refresh token without needing user to log in again. |
| Profile Information | user\_data | Contact information, home address, profile picture, and referral information. |
| Vehicle Information | vehicle\_device\_data | Allow access to your vehicle's live data, service history, service scheduling data, service communications, eligible upgrades, nearby Superchargers and ownership details. |
| Vehicle Location | vehicle\_location | Allow access to vehicle location information, including data such as precise location, and coarse location for approximate location services. |
| Vehicle Commands | vehicle\_cmds | Commands like add/remove driver, access Live Camera, unlock, wake up, remote start, and schedule software updates. |
| Vehicle Charging Management | vehicle\_charging\_cmds | Vehicle charging history, billed amount, charging location, commands to schedule, and start/stop charging. |
| Vehicle Specs | vehicle\_specs | Access detailed vehicle specifications. This scope can only be used by [Partner Tokens](https://developer.tesla.com/docs/fleet-api/authentication/partner-tokens) and can be used for any vehicle without owner authorization. |
| Energy Product Information | energy\_device\_data | Energy live status, site info, backup history, energy history, and charge history. |
| Energy Product Settings | energy\_cmds | Update settings like backup reserve percent, operation mode, and storm mode. |
| Enterprise Management | enterprise\_management | Allow access to enterprise management functions for businesses. |

## Useful Links

The OAuth server's metadata file can be found at: [https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/thirdparty/.well-known/openid-configuration](https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/thirdparty/.well-known/openid-configuration).

A Postman collection with these requests can be found [here](https://www.postman.com/crimson-space-512892/workspace/fleet-api/collection/33220881-5d29d2ee-0aad-494c-b469-c2d510125f5b).

---

## Partner Tokens

`POST https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/token`

Generates a token to be used for managing a partner's account or devices they own. Authentication endpoints are not billed.

### Parameters

| Name | Required | Example | Description |
| --- | --- | --- | --- |
| grant\_type | Yes | client\_credentials | Grant type must be client\_credentials. |
| client\_id | Yes | abc-123 | Partner application client ID. |
| client\_secret | Yes | secret-password | Partner application client secret. |
| audience | Yes | [https://fleet-api.prd.na.vn.cloud.tesla.com](https://fleet-api.prd.na.vn.cloud.tesla.com/) | Audience for the generated token. Must be a Fleet API [base URL](https://developer.tesla.com/docs/fleet-api/getting-started/regions-countries#base-urls-by-region) |
| scope | No | openid user\_data vehicle\_device\_data vehicle\_cmds vehicle\_charging\_cmds | Space-delimited list of [scopes](https://developer.tesla.com/docs/fleet-api/authentication/overview#scopes). |

### Example Request

```bash
CLIENT_ID=<command to obtain a client_id>
CLIENT_SECRET=<secure command to obtain a client_secret>
AUDIENCE="https://fleet-api.prd.na.vn.cloud.tesla.com"
# Partner authentication token request
curl --request POST \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode "client_id=$CLIENT_ID" \
  --data-urlencode "client_secret=$CLIENT_SECRET" \
  --data-urlencode 'scope=openid vehicle_device_data vehicle_cmds vehicle_charging_cmds' \
  --data-urlencode "audience=$AUDIENCE" \
  'https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/token'
```

---

## Third-Party Tokens

Use the `authorization_code` grant flow to generate a token on behalf of a customer. This allows API calls using the [scopes](https://developer.tesla.com/docs/fleet-api/authentication/overview#scopes) granted by the customer. Authentication endpoints are not billed.

### Step 1: User Authorization

To initiate the authorization code flow, direct the customer to an `/authorize` request.

`https://auth.tesla.com/oauth2/v3/authorize`

#### Parameters

| Name | Required | Example | Description |
| --- | --- | --- | --- |
| response\_type | Yes | code | A string, always use the value "code". |
| client\_id | Yes | abc-123 | Partner application client ID. |
| redirect\_uri | Yes | https://example.com/auth/callback | Partner application callback url, spec: [rfc6749](https://www.rfc-editor.org/rfc/rfc6749#section-3.1.2). |
| scope | Yes | openid offline\_access user\_data vehicle\_device\_data vehicle\_cmds vehicle\_charging\_cmds | Space delimited list of [scopes](https://developer.tesla.com/docs/fleet-api/authentication/overview#scopes), include openid and offline\_access to obtain a refresh token. |
| state | Yes | db4af3f87... | Random value used for validation. |
| nonce | No | 7baf90cda... | Random value used for replay prevention. |
| prompt\_missing\_scopes | No | true or false | When true, the user will be prompted to authorize scopes, if they have not already granted all required scopes. |
| require\_requested\_scopes | No | true or false | When true, the user must authorize all requested scopes to proceed. |
| show\_keypair\_step | No | true or false | Inform users there will be a second step in the authorization flow for virtual key pairing. This is meant to be used for cases where an application immediately redirects users to virtual key paring after receiving the authorization code callback. |

#### Example Request

```
https://auth.tesla.com/oauth2/v3/authorize?&client_id=$CLIENT_ID&locale=en-US&prompt=login&redirect_uri=$REDIRECT_URI&response_type=code&scope=openid%20vehicle_device_data%20offline_access&state=$STATE
```

### Step 2: Callback

After the user authorizes their account with Tesla, they will be redirected to the specified `redirect_uri`.

Extract the `code` URL parameter from this callback.

### Step 3: Code Exchange

Execute a code exchange call to generate a token. The `access_token` can be used for subsequent requests to Fleet API on behalf of the user.

If using the `offline_access` scope, save the `refresh_token` to generate tokens in the future. The refresh token is single use only and expires after 3 months.

An `invalid_auth_code` response likely means the `code` is expired.

Important: calls to `/token` must use the `fleet-auth.prd.vn.cloud.tesla.com` domain as these calls can come from application servers and require different rate limits.

`POST https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/token`

#### Parameters

| Name | Required | Example | Description |
| --- | --- | --- | --- |
| grant\_type | Yes | authorization\_code | Grant type must be authorization\_code. |
| client\_id | Yes | abc-123 | Partner application client ID. |
| client\_secret | Yes | secret-password | Partner application client secret. |
| audience | Yes | [https://fleet-api.prd.na.vn.cloud.tesla.com](https://fleet-api.prd.na.vn.cloud.tesla.com/) | Audience for the generated token. Must be a Fleet API [base URL](https://developer.tesla.com/docs/fleet-api/getting-started/regions-countries#base-urls-by-region). |
| redirect\_uri | Yes | https://example.com/auth/callback | Partner application callback url, spec: [rfc6749](https://www.rfc-editor.org/rfc/rfc6749#section-3.1.2). |
| scope | No | openid offline\_access user\_data vehicle\_device\_data vehicle\_cmds vehicle\_charging\_cmds | Space-delimited list of [scopes](https://developer.tesla.com/docs/fleet-api/authentication/overview#scopes). |

#### Example Request

```bash
# Authorization code token request
CODE=<extract from callback>
curl --request POST \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=authorization_code' \
  --data-urlencode "client_id=$CLIENT_ID" \
  --data-urlencode "client_secret=$CLIENT_SECRET" \
  --data-urlencode "code=$CODE" \
  --data-urlencode "audience=$AUDIENCE" \
  --data-urlencode "redirect_uri=$CALLBACK" \
  'https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/token'
# Extract access_token and refresh_token from this response
```

### Refresh Tokens

Use the refresh token to generate a new access token and refresh token. When exchanging a refresh token, ensure the new refresh token is saved for use on the next exchange. To support cases where applications fail to save a new refresh token, the most recently used refresh token is valid for up to 24 hours.

There are two common failure modes for refresh token exchange that return a `401 - login_required` response:

1. The refresh token is expired or has been cycled out by newer refresh tokens.
2. The user has reset their password.

#### Parameters

| Name | Required | Example | Description |
| --- | --- | --- | --- |
| grant\_type | Yes | refresh\_token | Grant type must be refresh\_token. |
| client\_id | Yes | abc-123 | Partner application client ID. |
| refresh\_token | Yes | NA\_a90869e9d... | Refresh token from the code exchange response. |

#### Example Request

```bash
# Refresh token request
REFRESH_TOKEN=<extract from authorization code token request>
curl --request POST \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=refresh_token' \
  --data-urlencode "client_id=$CLIENT_ID" \
  --data-urlencode "refresh_token=$REFRESH_TOKEN" \
  'https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/token'
```

### Scope Changes

Once a user has granted scopes to an application, they can modify scopes or revoke access using the consent management page:

`https://auth.tesla.com/user/revoke/consent?revoke_client_id=$CLIENT_ID&back_url=$RETURN_URL`

Scope modifications are compatible with existing refresh tokens and will be applied to new access tokens.

Scope additions can be made by sending the user an [/authorize](https://developer.tesla.com/docs/fleet-api/authentication/third-party-tokens#step-1-user-authorization) link with `prompt_missing_scopes=true`

---

## Third-Party Business Tokens

Generate a token on behalf of a business. This allows API calls using the [scopes](https://developer.tesla.com/docs/fleet-api/authentication/overview#scopes) granted by the business. Authentication endpoints are not billed. Note: third-party business tokens are incompatible with user endpoints, as there is no user context.

### Step 1: Navigate to Consent Management

Developer administrator navigates to [Tesla for Business](https://www.tesla.com/teslaaccount/business).

Select "Account" Tab.

Select "Consent Management" under Access Management in the sidemenu.

### Step 2: Generate Invitation

Click on the "Request Consent" button.

Select a developer application from the dropdown menu.

Enter email of a business admin and submit.

An email will be sent to the business contact to approve the request from 'noreply@tesla.com' with the following subject "Access Request from _application\_name_".

### Step 3: Authorize Application

Business contact opens the approval email and signs in with their admin credentials.

They will be prompted to select a business account and grant application scopes.

### Step 4: Obtain Authorization Code

After access has been granted, a developer administrator can obtain the authorization code from consent management page within [Tesla for Business](https://www.tesla.com/teslaaccount/business).

### Step 5: Generate Third-Party Business Token

Execute the following request to generate a token.

`POST https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/token`

#### Parameters

| Name | Required | Example | Description |
| --- | --- | --- | --- |
| grant\_type | Yes | client\_credentials | Grant type must be client\_credentials. |
| client\_id | Yes | abc-123 | Partner application client ID that was granted access |
| client\_secret | Yes | secret-password | Partner application client secret. |
| scope | Yes | user\_data vehicle\_device\_data vehicle\_cmds vehicle\_charging\_cmds | Space delimited list of [scopes](https://developer.tesla.com/docs/fleet-api/authentication/overview#scopes) |
| audience | Yes | [https://fleet-api.prd.na.vn.cloud.tesla.com](https://fleet-api.prd.na.vn.cloud.tesla.com/) | Audience for the generated token. Must be a Fleet API [base URL](https://developer.tesla.com/docs/fleet-api/getting-started/regions-countries#base-urls-by-region). |
| auth\_code | Yes | 7baf90cda... | Authorization code obtained from Step 4 |

#### Example Request

```bash
# Third-party business token request
curl --request POST \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode "client_id=$CLIENT_ID" \
  --data-urlencode "client_secret=$CLIENT_SECRET" \
  --data-urlencode "auth_code=$AUTHCODE" \
  --data-urlencode "audience=$AUDIENCE" \
  --data-urlencode "scope=$SCOPE" \
  'https://fleet-auth.prd.vn.cloud.tesla.com/oauth2/v3/token'
# Extract access_token from this response
```

---

## Source

- [Authentication Overview](https://developer.tesla.com/docs/fleet-api/authentication/overview)
- [Partner Tokens](https://developer.tesla.com/docs/fleet-api/authentication/partner-tokens)
- [Third-Party Tokens](https://developer.tesla.com/docs/fleet-api/authentication/third-party-tokens)
- [Third-Party Business Tokens](https://developer.tesla.com/docs/fleet-api/authentication/third-party-business-tokens)
