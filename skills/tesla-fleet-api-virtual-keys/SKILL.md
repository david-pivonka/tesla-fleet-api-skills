---
name: tesla-fleet-api-virtual-keys
description: Use when setting up or managing Tesla virtual keys for third-party applications, including key pair generation, hosting public keys, pairing keys to vehicles, understanding the key-pairing deep link flow, or revoking key access.
---

# Tesla Fleet API Virtual Keys

## Virtual Keys for Third-Party Applications

Tesla customers can authorize third-party applications to access their account. Even after authorizing a third-party application, some functionality requires an additional layer of security. These functionalities are also restricted based on the granular access granted during the authorization flow. Adding an application's virtual key to a vehicle grants the application the ability to:

- Receive realtime vehicle data.
- Execute commands (open trunk, unlock, etc).

### How can access be revoked?

The user is always in control. The key can be removed anytime on the Locks screen on the vehicle. Removing access will immediately remove the application's ability to send commands and stream realtime vehicle data.

To revoke these without physical access to the vehicle, third-party app permissions can be modified via the [Account Security page](https://accounts.tesla.com/en_US/account-settings/security?tab=tpty-apps).

### What is the relationship between virtual key and the access granted during authorization?

The virtual key is an additional layer of security beyond the authorization flow. It ensures the vehicle only communicates with authorized parties. Even with a virtual key on a vehicle, the third-party application will only be able to access the functionality granted during authorization.

### How is a virtual key added to a vehicle?

The third-party application will provide a link or QR code which opens the Tesla mobile app. The user can follow the prompts to add the virtual key to their vehicle.

The link will be in the form:

```
https://www.tesla.com/_ak/<developer-domain>
```

---

## Developer's Guide to Virtual Keys

A virtual key is a public/private key pair which enables authorization when interacting with a vehicle. The public key must be added to the vehicle by a trusted user and the private key is kept securely on the application's server. Before executing a command or accepting a Fleet Telemetry configuration, the vehicle ensures the payload is signed by a private key whose public key is present on the vehicle.

### Design Explanation

The virtual key provides a crucial layer of protection for users. Adding the key to a vehicle requires a trusted user-in-the-loop, preventing even Tesla's backend from accessing these capabilities. This ensures only authorized parties are able to execute commands or access device data through Fleet Telemetry. If at any time the user wishes to revoke access, they can remove the virtual key from the Locks screen.

### Setup Steps

#### Creating a Key Pair

To create a private key, run:

```bash
openssl ecparam -name prime256v1 -genkey -noout -out private-key.pem
```

Then, generate the associated public key.

```bash
openssl ec -in private-key.pem -pubout -out public-key.pem
```

Note: the vehicle only supports prime256v1 keys.

#### Hosting the Public Key

This public key must remain available at:

```
https://developer-domain.com/.well-known/appspecific/com.tesla.3p.public-key.pem
```

> Note: private-key.pem needs to be kept secret and should never be hosted on a domain.

After the public key is publicly accessible, call the [Partner Account register](https://developer.tesla.com/docs/fleet-api/endpoints/partner-endpoints#register) endpoint to enroll this key with Tesla.

#### Adding to a Vehicle

Applications will have their virtual key added automatically to vehicles purchased through the [B2B program](https://accounts.tesla.com/business/get-started). Note: these vehicles must have fewer than 20 paired keys and must not require the vehicle command protocol; both of these states are present on the [fleet\_status](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-status) endpoint. Vehicles purchased outside the B2B program do not allow Tesla to remotely add keys. For these cases, the virtual key must be added by a user with vehicle access.

To request virtual key pairing via the Tesla mobile app:

1. Ensure the user has [authorized the application](https://developer.tesla.com/docs/fleet-api/authentication/third-party-tokens#step-1-user-authorization) and granted the `vehicle_device_data`, `vehicle_cmds`, or `vehicle_location` scopes.
2. Direct the user to the key pairing deep link with the Application's domain:

```
https://tesla.com/_ak/*developer-domain.com*
```

Users with multiple vehicles can select the vehicle before opening the key paring link, or an optional `vin` parameter can be added:

```
https://tesla.com/_ak/*developer-domain.com*?vin=VIN123
```

#### Removing Key

To remove a key, the user must navigate to the Locks screen in the vehicle and delete the key. Access can also be revoked remotely by revoking the third-party application's access.

### Terminology

- **Virtual key:** A virtual key is a public/private key pair used by a developer application to securely communicate with a vehicle.
- **Public key:** A cryptographic key used by the vehicle to validate a payload comes from a trusted source.
- **Private key:** A cryptographic key used by the Vehicle Command Proxy to sign payloads sent to the vehicle. The private key must be kept secret to prevent unauthorized access to the vehicle.
- **Signed commands:** A signed command is a command (such as unlock door) which is signed by the application's private key. The easiest method to sign commands is through the Vehicle Command Proxy.

---

## Source

- [Virtual Keys Overview](https://developer.tesla.com/docs/fleet-api/virtual-keys/overview)
- [Virtual Keys Developer Guide](https://developer.tesla.com/docs/fleet-api/virtual-keys/developer-guide)
