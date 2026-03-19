---
name: tesla-fleet-api-vehicles
description: Use when working with Tesla vehicle data endpoints (list vehicles, get vehicle data, wake up, fleet status, telemetry config) or sending vehicle commands (lock/unlock, climate, charging, trunk, etc.) via the Tesla Fleet API.
---

# Tesla Fleet API Vehicle Endpoints and Commands

## Vehicle Endpoints

### drivers

```
GET /api/1/vehicles/{vin}/drivers
```

Returns all allowed drivers for a vehicle. This endpoint is only available for the vehicle owner.

### drivers remove

```
DELETE /api/1/vehicles/{vin}/drivers
```

Removes driver access from a vehicle. Share users can only remove their own access. Owners can remove share access or their own.

### eligible\_subscriptions

```
GET /api/1/dx/vehicles/subscriptions/eligibility?vin={vin}
```

Returns eligible vehicle subscriptions.

### eligible\_upgrades

```
GET /api/1/dx/vehicles/upgrades/eligibility?vin={vin}
```

Returns eligibile vehicle upgrades.

### enterprise\_payer

```
POST /api/1/dx/enterprise/v1/{vin}/payer
```

Set payer roles for a vehicle.

### enterprise\_roles

```
GET /api/1/dx/enterprise/v1/{vin}/roles
```

Get enterprise roles for a vehicle.

### fleet\_status

```
POST /api/1/vehicles/fleet_status
```

Provides information necessary to determine a vehicle's state as it pertains to the application.

- `vehicle_command_protocol_required`: If the vehicle requires the [Vehicle Command Protocol](https://github.com/teslamotors/vehicle-command/).
- `safety_screen_streaming_toggle_enabled`: If the user has toggled the Allow Third-Party App Data Streaming toggle in the Safety screen. This option is only available on older Model S and Model X vehicles with Intel based car computers.
- `firmware_version`: The firmware version of the vehicle.
- `fleet_telemetry_version`: The version of the fleet telemetry client running on the vehicle. This is used to identify client capabilities.
- `total_number_of_keys`: The number of keys on the vehicle. A maximum of 20 keys are supported.
- `discounted_device_data`: If the vehicle qualifies for discounted vehicle\_data calls. This is only available when the endpoint is called with one VIN.

### fleet\_telemetry\_config create

```
POST /api/1/vehicles/fleet_telemetry_config
```

Configures vehicles to connect to a self-hosted [fleet-telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry) server. This endpoint should be called through the Vehicle Command Proxy. The configured private key will be used to sign the configuration. The endpoint can be used to create or update configurations.

Available fields are described on the [Available Data](https://developer.tesla.com/docs/fleet-api/fleet-telemetry/available-data) page.

> Note: legacy applications configured using a CSR may still call this endpoint directly. It is recommended to transition to using the vehicle-command proxy.

If any specified VINs are not configured, the response will include `skipped_vehicles`. VINs may be rejected for a few reasons:

- `missing_key`: The virtual key has not been added to the vehicle. [Distributing a public key](https://github.com/teslamotors/vehicle-command?tab=readme-ov-file#distributing-your-public-key).
- `unsupported_hardware`: Pre-2018 Model S and X are not supported.
- `unsupported_firmware`:
  - If calling directly, vehicles running firmware version earlier than `2023.20`.
  - If using the vehicle-command HTTP proxy, vehicles running firmware version earlier than `2024.26`.
  - For Intel Atom based Model S or Model X, vehicles running firmware version earlier than `2025.20`
- `max_configs`: Vehicles that already have five configurations present.

Fleet Telemetry configuration will automatically be removed if a user revokes an application's access.

### fleet\_telemetry\_config delete

```
DELETE /api/1/vehicles/{vin}/fleet_telemetry_config
```

Remove a fleet telemetry configuration from a vehicle. Removes the configuration for any vehicle if called with a partner token.

### fleet\_telemetry\_config get

```
GET /api/1/vehicles/{vin}/fleet_telemetry_config
```

Fetches a vehicle's fleet telemetry config. `synced` set to `true` means the vehicle has adopted the target config. `synced` set to `false` means the vehicle will attempt to adopt the target config when it next establishes a backend connection. Note that the vehicle only allows 3 configurations per vehicle for streaming via fleet telemetry. If `limit_reached` set to `true`, vehicle has reached max supported applications and new fleet telemetry requests cannot be added to the vehicle.

### fleet\_telemetry\_config\_jws

```
POST /api/1/vehicles/fleet_telemetry_config_jws
```

Configures vehicles to connect to a self-hosted [fleet-telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry) server by accepting a signed configuration token.

> **It is not recommended to use this endpoint directly.**

The recommended approach for configuring vehicles is calling the [fleet\_telemetry\_config create](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-telemetry-config-create) endpoint through the [vehicle-command](https://github.com/teslamotors/vehicle-command) proxy. This will automatically sign the configuration using the configured private key and forward the request to this endpoint.

If using this endpoint directly, the JWS token must be crafted using a Schnorr signatures algorithm using [NIST P-256](https://csrc.nist.gov/csrc/media/events/workshop-on-elliptic-curve-cryptography-standards/documents/papers/session6-adalier-mehmet.pdf) and SHA-256.

VINs may be rejected for a few reasons:

- `missing_key`: The virtual key has not been added to the vehicle. [Distributing a public key](https://github.com/teslamotors/vehicle-command?tab=readme-ov-file#distributing-your-public-key).
- `unsupported_hardware`: Pre-2021 Model S and X are not supported.
- `unsupported_firmware`: Vehicles running firmware version earlier than 2024.26.

### fleet\_telemetry\_errors

```
GET /api/1/vehicles/{vin}/fleet_telemetry_errors
```

Returns recent fleet telemetry errors reported for the specified vehicle after receiving the config.

### list

```
GET /api/1/vehicles
```

Returns vehicles belonging to the account. This endpoint is paginated with a default page size of 100 vehicles.

### mobile\_enabled

```
GET /api/1/vehicles/{vin}/mobile_enabled
```

Returns whether or not mobile access is enabled for the vehicle.

### nearby\_charging\_sites

```
GET /api/1/vehicles/{vin}/nearby_charging_sites
```

Returns the charging sites near the current location of the vehicle.

### options

```
GET /api/1/dx/vehicles/options?vin={vin}
```

Returns vehicle option details.

### recent\_alerts

```
GET /api/1/vehicles/{vin}/recent_alerts
```

List of recent alerts

### release notes

```
GET /api/1/vehicles/{vin}/release_notes
```

Returns firmware release notes.

### service\_data

```
GET /api/1/vehicles/{vin}/service_data
```

Fetches information about the service status of the vehicle.

### share\_invites

```
GET /api/1/vehicles/{vin}/invitations
```

Returns the active share invites for a vehicle. This endpoint is paginated with a max page size of 25 records.

### share\_invites create

```
POST /api/1/vehicles/{vin}/invitations
```

- Each invite link is for single-use and expires after 24 hours.
- An account that uses the invite will gain Tesla app access to the vehicle, which allows it to do the following:
  - View the live location of the vehicle.
  - Send remote commands.
  - Download the user's Tesla profile to the vehicle.
- To remove access, use the revoke API.
- If a user does not have the Tesla app installed, they will be directed to this [webpage](https://www.tesla.com/_rs/test) for guidance.
- A user can set up their phone as key with the Tesla app when in proximity of the vehicle.
- The app access provides DRIVER privileges, which do not encompass all OWNER features.
- Up to five drivers can be added at a time.
- This API does not require the car to be online.

### share\_invites redeem

```
POST /api/1/invitations/redeem
```

Redeems a share invite. Once redeemed, the account will gain access to the vehicle within the Tesla app.

### share\_invites revoke

```
POST /api/1/vehicles/{vin}/invitations/{id}/revoke
```

Revokes a share invite. This invalidates the share and makes the link invalid.

### signed\_command

```
POST /api/1/vehicles/{vin}/signed_command
```

Signed Commands is a generic endpoint replacing legacy commands. It accepts any of the scopes listed above, depending on the type of command. It uses the Tesla Vehicle Command Protocol to execute commands on a vehicle. Please see the [vehicle command SDK - tesla-http-proxy](https://github.com/teslamotors/vehicle-command) for more information.

### specs

```
GET /api/1/vehicles/{vin}/specs
```

Returns vehicle specifications as recorded at the time of sale. **This endpoint has special pricing**: $0.10 per successful result.

This endpoint can only be accessed with [Partner Tokens](https://developer.tesla.com/docs/fleet-api/authentication/partner-tokens) and can be used for any vehicle without owner authorization.

### vehicle

```
GET /api/1/vehicles/{vin}
```

Returns information about a vehicle.

### vehicle\_data

```
GET /api/1/vehicles/{vin}/vehicle_data
```

Makes a live call to the vehicle to fetch realtime information. Regularly polling this endpoint is not recommended and will be expensive. Instead, [Fleet Telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry) provides an efficient data stream for online vehicles.

For vehicles running firmware versions 2023.38+, location\_data is required to fetch vehicle location. This will result in a location sharing icon to show on the vehicle UI.

### wake\_up

```
POST /api/1/vehicles/{vin}/wake_up
```

Wakes the vehicle from sleep, which is a state to minimize idle energy consumption.

### warranty\_details

```
GET /api/1/dx/warranty/details
```

Returns the warranty information for a vehicle.

---

## Vehicle Commands

Vehicle commands allow direct interaction with a vehicle. To accept commands, a vehicle must have an application's virtual key installed. Full details about virtual keys are available in the virtual keys [developer guide](https://developer.tesla.com/docs/fleet-api/virtual-keys/developer-guide). The Vehicle Command Proxy exposes a REST API for sending commands.

The [Vehicle Command Proxy](https://github.com/teslamotors/vehicle-command) exposes endpoints identical to the ones described below. When it receives a request, it signs the command with a virtual key before passing the request to Fleet API. If a command is not signed, the vehicle will reject the request and perform no action. This ensures unauthorized parties are not able to send commands.

> Note: The Vehicle Commands Proxy is not required for most business vehicles and Pre-2021 S and X vehicles.

### actuate\_trunk

```
POST /api/1/vehicles/{vin}/command/actuate_trunk
```

Controls the front (which\_trunk: "front") or rear (which\_trunk: "rear") trunk.

### add\_charge\_schedule

```
POST /api/1/vehicles/{vin}/command/add_charge_schedule
```

Add a schedule for vehicle charging. To view existing schedules, call the [vehicle\_data](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#vehicle-data) endpoint and request `charge_schedule_data`.

Related: [remove charge schedule](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-commands#remove-charge-schedule)

### add\_precondition\_schedule

```
POST /api/1/vehicles/{vin}/command/add_precondition_schedule
```

Add or modify a preconditioning schedule. To view existing schedules, call the [vehicle\_data](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#vehicle-data) endpoint and request `preconditioning_schedule_data`.

Related: [remove precondition schedule](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-commands#remove-precondition-schedule)

### adjust\_volume

```
POST /api/1/vehicles/{vin}/command/adjust_volume
```

Adjusts vehicle media playback volume. This command requires the user to be present and mobile access to be enabled.

### auto\_conditioning\_start

```
POST /api/1/vehicles/{vin}/command/auto_conditioning_start
```

Starts climate preconditioning.

### auto\_conditioning\_stop

```
POST /api/1/vehicles/{vin}/command/auto_conditioning_stop
```

Stops climate preconditioning.

### cancel\_software\_update

```
POST /api/1/vehicles/{vin}/command/cancel_software_update
```

Cancels the countdown to install the vehicle software update. This operation will no longer work after the vehicle begins the software installation.

### charge\_max\_range

```
POST /api/1/vehicles/{vin}/command/charge_max_range
```

Charges in max range mode -- we recommend limiting the use of this mode to long trips.

### charge\_port\_door\_close

```
POST /api/1/vehicles/{vin}/command/charge_port_door_close
```

Closes the charge port door. This command will return errors depending on the vehicle state.

- `cable connected` - a charge cable is plugged into the vehicle.
- `non-motorized charge port` - the vehicle is not equipped with a motorized charge port. This applies to older Model S and Model X vehicles.
- `already closed` - the charge port door is already closed.

### charge\_port\_door\_open

```
POST /api/1/vehicles/{vin}/command/charge_port_door_open
```

Opens the charge port door. This command will return errors depending on the vehicle state.

- `car_wash` - the vehicle is in car wash mode.
- `not allowed` - the vehicle's drive rail in engaged or the vehicle is not in park.

### charge\_standard

```
POST /api/1/vehicles/{vin}/command/charge_standard
```

Charges in Standard mode. This command may return `already_started` if the existing charge limit request is already less than or equal to the standard/default charge limit.

### charge\_start

```
POST /api/1/vehicles/{vin}/command/charge_start
```

Starts charging the vehicle. This command may return errors if the vehicle is unable to begin charging.

- `complete` - the vehicle has already completed charging.
- `is_charging` - the vehicle is already charging.
- `disconnected` - the vehicle is not connected to a charger.

---

## Source

- [Vehicle Endpoints](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints)
- [Vehicle Commands](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-commands)
