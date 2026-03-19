---
name: tesla-fleet-api-overview
description: Use when getting started with the Tesla Fleet API, understanding API conventions, request/response formats, status codes, regional base URLs, best practices, or legal requirements.
---

# Tesla Fleet API Overview

## What is Fleet API?

Fleet API is a data and command service providing access to Tesla vehicles and energy devices. Partners can interact with their own devices or devices for which they have been granted access by a customer.

Follow the onboarding process below to register and get an API key to interact with Tesla's API endpoints. Applications can request vehicle owners for permission to view account information, get vehicle status or even issue remote commands. Vehicle owners maintain control over which application they grant access to, and can change these settings at any time.

### Step 1: Create a Tesla Account

Create a Tesla account and ensure it has a verified email and multi-factor authentication enabled.

[Create Account](https://developer.tesla.com/teslaaccount)

### Step 2: Create an Application

Click the button below to request app access. Provide legal business details, application name, description, and purpose of usage.

While requesting access, select the scopes used by the application. Reference the [authentication overview page](https://developer.tesla.com/docs/fleet-api/authentication/overview#scopes) for a list of available scopes.

> Note: account creation requests can be automatically rejected if the application name already exists.

[Create Application and Access Dashboard](https://developer.tesla.com/dashboard)

### Step 3: Generate a Public/Private Key Pair

A public key must be hosted on the application's domain before making calls to Fleet API.

The key is used to validate ownership of the domain and provide additional security when using [Vehicle Commands](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-commands) and [Fleet Telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry).

To create a private key, run:

```
openssl ecparam -name prime256v1 -genkey -noout -out private-key.pem
```

Then, generate the associated public key.

```
openssl ec -in private-key.pem -pubout -out public-key.pem
```

This public key should be available at:

```
https://developer-domain.com/.well-known/appspecific/com.tesla.3p.public-key.pem
```

> Note: private-key.pem needs to be kept secret and should not be hosted on a domain.

### Step 4: Call the Register Endpoint

Next, generate a [partner authentication token](https://developer.tesla.com/docs/fleet-api/authentication/partner-tokens) and use it to call the [register endpoint](https://developer.tesla.com/docs/fleet-api/endpoints/partner-endpoints#register) to complete registration with Fleet API. _Note: The register call needs to be completed in each [region](https://developer.tesla.com/docs/fleet-api/getting-started/regions-countries) of operation._

### Next Steps

Now that the register endpoint has been called, Fleet API is configured and ready to receive requests.

Next steps to take:

- Selecting the proper authentication token type and generating tokens. [Authentication overview](https://developer.tesla.com/docs/fleet-api/authentication/overview).
- [Pairing a public key to a vehicle](https://developer.tesla.com/docs/fleet-api/virtual-keys/developer-guide#adding-to-a-vehicle). This is required to send [Vehicle Commands](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-commands) and setup [Fleet Telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry).
- Configuring [Fleet Telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry) which streams data directly to a server.

---

## Conventions

### Request Format

Requests require the HTTP header `'Content-Type'` with the value `'application/json'`. In addition, all authenticated endpoints require the standard Bearer Authorization header and a valid token.

```
  Content-Type: application/json
  Authorization: Bearer 8s2wfclhyp5iiikowm3ocnfalt7qfl7es8xhuda3ttusslssx6c14hq7yocp62c5
```

POST request parameters are expected to be a JSON object in the body.

### Response Format

Responses are returned as a JSON object with the following common fields:

| Field | Description |
| --- | --- |
| response: json | JSON representing the response. May be a scalar, an array or a object depending on the specific request. |
| error: short-string | Short error "enum" like "not\_found", "invalid\_resource", "invalid\_password". |
| error\_description: long-string | Additional error information. |
| messages: {"field1":\["problem1","problem2"\],...} | Data validation issues, especially on a 422 responses. |

### Response Codes

Not all possible response codes are covered in Endpoint examples. The following are common meanings of status codes. The response body is typically JSON-encoded with details in the "error" field.

#### Successes

| Status Code | Description | Detail |
| --- | --- | --- |
| 200 | Ok | The request was handled successfully. |
| 201 | Created | The record was created successfully. |

#### Client Errors

| Status Code | Description | Detail |
| --- | --- | --- |
| 400 | Bad Request |  |
|  |  | - invalid\_command - The data request or command is unknown. |
|  |  | - invalid\_field - A field in the input is not valid. |
|  |  | - invalid\_request - The request body is not valid, a description giving a more specific error message may be returned. |
|  |  | - invalid\_auth\_code - The "code" in request body is invalid, generate a new one and try again. |
|  |  | - invalid\_redirect\_url - Invalid redirect URI/URL. The authorize redirect URI and token redirect URI must match. |
|  |  | - unsupported\_grant\_type - The grant type is invalid. Use one of: client\_credentials, refresh\_token, authorization\_code. |
|  |  | - unauthorized\_client - We don't recognize this client\_id and client\_secret combination. Use the client\_id and client\_secret that has been granted for the application. |
| 401 | Unauthorized |  |
|  |  | - mobile\_access\_disabled - The vehicle has turned off remote access. |
|  |  | - no response body - The OAuth token has expired. |
|  |  | - login\_required - The user has reset their password and a new auth code is required, the refresh\_token has already been used, or the user has revoked application access. |
| 402 | Payment Required | Payment is required in order to use the API (non-free account only) |
| 403 | Forbidden |  |
|  |  | - Access to this resource is not authorized, developers should check required [scopes](https://developer.tesla.com/docs/fleet-api/authentication/overview#scopes). |
|  |  | - [Tesla Vehicle Command Protocol](https://developer.tesla.com/docs/fleet-api/announcements#2023-10-09-rest-api-vehicle-commands-endpoint-deprecation-warning) required in order to interact with the devices. |
| 404 | Not Found | The requested resource does not exist. |
| 405 | Not Allowed | The operation is not allowed. |
| 406 | Not Acceptable | The HTTP request does not have a Content-Type header set to `application/json`. |
| 408 | Device Not Available | If the vehicle is not "online" when a request is made. |
| 412 | Precondition Failed | A condition has not been met to process the request. |
|  |  | - Unregistered account - first call the [partner account register](https://developer.tesla.com/docs/fleet-api/endpoints/partner-endpoints#register) endpoint. |
| 418 | Client Too Old (Not supported) | Mobile application needs to be updated (Tesla App only). |
| 421 | Incorrect region | This user is not present in the current region. See the [regional requirements section](https://developer.tesla.com/docs/fleet-api/getting-started/regions-countries) for more information. |
| 422 | Invalid Resource | There is a semantic problem with the data, e.g. missing or invalid data. |
|  |  | - Vehicle does not yet support the [Tesla Vehicle Command Protocol](https://github.com/teslamotors/vehicle-command). |
| 423 | Locked | Account is locked, and must be unlocked by Tesla. No response body. |
| 429 | Rate limited | Account or server is rate limited. This happens when too many requests are made by an account. |
|  |  | - Check the 'RateLimit-Reset' or 'Retry-After' request headers to determine when to make the next request. |
| 451 | Resource Unavailable For Legal Reasons | Querying for a user/vehicle without proper privacy settings (e.g. wrong region). |
| 499 | Client Closed Request | Client has closed the request before the server could send a response. |

#### Server Errors

| Status Code | Description | Detail |
| --- | --- | --- |
| 500 | Internal server error | An error occurred while processing the request. |
| 503 | Service Unavailable | Either an internal service or a vehicle did not respond (timeout). |
| 504 | Gateway Timeout | Server did not receive a response. |

#### Device Errors

| Status Code | Description | Detail |
| --- | --- | --- |
| 540 | Device Unexpected response | Vehicle responded with an error - might need a reboot, OTA update, or service. |

### API Status

`GET /status`

```
curl 'https://fleet-api.prd.na.vn.cloud.tesla.com/status'
```

This endpoint returns the string "ok" if the API is operating normally. No HTTP headers are required.

---

## Regions and Countries

### Base URLs by Region

Fleet API is available regionally. Use the appropriate [region](https://developer.tesla.com/docs/fleet-api/endpoints/user-endpoints#region) for each user.

- North America, Asia-Pacific (excluding China): [https://fleet-api.prd.na.vn.cloud.tesla.com](https://fleet-api.prd.na.vn.cloud.tesla.com/)
- Europe, Middle East, Africa: [https://fleet-api.prd.eu.vn.cloud.tesla.com](https://fleet-api.prd.eu.vn.cloud.tesla.com/)
- China: [https://fleet-api.prd.cn.vn.cloud.tesla.cn](https://fleet-api.prd.cn.vn.cloud.tesla.cn/)
  - Localized documentation at [https://developer.tesla.cn/docs/fleet-api](https://developer.tesla.cn/docs/fleet-api)
  - To make calls to vehicles in China, create an account on [https://www.tesla.cn/](https://www.tesla.cn/) and create a separate application on [https://developer.tesla.cn/](https://developer.tesla.cn/). This requires a +86 phone number.

### Countries

Payment and modifying billing limit is available in these countries:

- North America: US, CA, MX, PR
- Europe: GB, NO, NL, DE, IE, FR, DK, SE, BE, SK, GR, AT, BG, HR, CH, CY, CZ, EE, FI, HU, IT, LV, LT, LU, MT, PL, PT, RO, SI, ES
- Asia-Pacific: JP, KR, AU, TW, NZ, HK, MO, MY, TH, PH

Countries will only be added where Tesla already sells vehicles.

---

## API Best Practices

### Avoid DNS caching

Fleet API high availability is guaranteed by dynamic IPs; addresses behind the DNS can change abruptly during regular operation. Excessive DNS TTL/caching can lead to stale DNS information. This can cause connection issues and errors.

The recommendation is to avoid altering the DNS TTL setting (use the default) to ensure that the DNS resolver is configured to follow the TTL values provided by the authoritative DNS servers.

### Avoid polling device data

Fleet API offers two methods to obtain realtime vehicle data: the [vehicle data](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#vehicle-data) endpoint and [Fleet Telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry). The vehicle data endpoint is meant to be used infrequently and should never be polled regularly. Fleet Telemetry supports ongoing data needs and is significantly cheaper.

Details of the cost reductions possible by migrating to Fleet Telemetry are available on the [Billing and Limits](https://developer.tesla.com/docs/fleet-api/billing-and-limits#cost-optimization-case-studies) page.

### Communication and updates

Important updates like breaking API changes will be emailed to Admins and App Developers. Updates that are broadly relevant will be posted to the [Announcements](https://developer.tesla.com/docs/fleet-api/announcements) section. Ensure all email addresses are registered as an App Developer or Admin on application accounts. To Add/modify contacts navigate to the Account -> User Management section of the Tesla business portal: [https://www.tesla.com/teslaaccount/business](https://www.tesla.com/teslaaccount/business).

### Ensure connectivity state before interacting with a device

It is an application's responsibility to ensure a device is online prior to sending commands. There are two options for monitoring the connectivity state of a vehicle:

- Fetch the [vehicle](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#vehicle) endpoint and inspect the `state` attribute. Ensure it is not `offline` or `asleep`.
- Monitor [connectivity events](https://github.com/teslamotors/fleet-telemetry?tab=readme-ov-file#detecting-vehicle-connectivity-changes) from [Fleet Telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry).

It is recommended to check connectivity state before sending paid requests such as vehicle data, commands, or wakes. After sending a wake request, it may take 10-60 seconds for the vehicle to connect.

> Note: Confirming the vehicle is online does not guarantee a request will be successful. Vehicles with poor connectivity may still return status code 408 (vehicle unavailable).

### Ensure virtual key presence prior to sending signed commands

Signed commands allow a vehicle to validate a command is coming from a trusted source. To establish this trust, the vehicle validates a received command is signed with a private key corresponding to a public key securely stored on the vehicle. The suggested method to send a signed command is using the [Vehicle Command](https://github.com/teslamotors/vehicle-command) HTTP proxy.

If the public key (also referred to as virtual key) is not present on the vehicle, the signed command will be rejected. The [fleet status](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-status) endpoint returns the key pairing state of a vehicle. To avoid being billed for a rejected command, ensure the key is present on the vehicle before sending a signed command.

### Ensure authorization tokens are not expired before making API calls

Fleet API bearer token used for authorization are simple JWT tokens. Before calling the API, renew tokens if they are within a minute of expiration. Securely caching tokens is a viable option for distributed applications.

### Respect local privacy laws and data governance

Fleet API is localized in multiple regions in accordance with local regulation (CCPA, GDPR, PIPL, etc.). The API may return some errors to guide developers, but it is the developer's responsibility to comply with security, data privacy, data transfer, and data governance regulations.

### Secure private keys and secrets at all time

Follow best security practices when manipulating private keys and secrets. Modern cloud providers offer key management services (such as AWS Key Management Service, Azure Key Vault, and Google Cloud Key Management Service) or hardware security module (HSM) solutions to create and manage private keys and secrets securely. It is important to not extract or transmit private keys over the network, particularly if they are not encrypted.

### Validate vehicle state after timeout errors

Timeouts can happen before or after a command is sent and executed in a vehicle, making it difficult to determine the vehicle's state when a timeout occurs. It is the developer's responsibility to ensure the vehicle is in the desired state. Most Fleet API commands are stateful and can be safely retried, but some commands (such as honk\_horn and media\_next\_track) may result in duplicated actions. Therefore, developers should exercise caution when retrying these commands to avoid unintended consequences.

### Rate limits for authentication requests

Authentication requests like [refresh token exchange](https://developer.tesla.com/docs/fleet-api/authentication/third-party-tokens#refresh-tokens) should not exceed 20 req/sec for any application or account. Above this rate may result in an application being throttled or blocked.

### Register Partner Accounts to all regions for maximum user compatibility

To maximize user compatibility, register partner accounts in all regions to ensure that users who are out of region are supported properly. All Fleet API regions can be found [here](https://developer.tesla.com/docs/fleet-api/getting-started/regions-countries) and the registration endpoint can be found [here](https://developer.tesla.com/docs/fleet-api/endpoints/partner-endpoints#register).

---

## Legal

All usage of Fleet API must be in compliance with the [Fleet API Agreement](https://www.tesla.com/legal/additional-resources#fleet-api-agreement). Accounts found in violation will be banned without notice.

---

## Source

- [What is Fleet API?](https://developer.tesla.com/docs/fleet-api/getting-started/what-is-fleet-api)
- [Conventions](https://developer.tesla.com/docs/fleet-api/getting-started/conventions)
- [Regions and Countries](https://developer.tesla.com/docs/fleet-api/getting-started/regions-countries)
- [Best Practices](https://developer.tesla.com/docs/fleet-api/getting-started/best-practices)
- [Legal](https://developer.tesla.com/docs/fleet-api/getting-started/legal)
