---
name: tesla-fleet-api-telemetry
description: Use when configuring or working with Tesla Fleet Telemetry for streaming vehicle data, understanding available telemetry fields, configuring telemetry servers, analyzing telemetry pricing, or troubleshooting telemetry connectivity.
---

# Tesla Fleet Telemetry

Fleet Telemetry is the most efficient and effective way of gathering data from vehicles. It allows vehicles to stream data directly to a server, eliminating the need to poll the [vehicle\_data](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#vehicle-data) endpoint. This prevents unnecessary vehicle wakes and battery drain. Fleet Telemetry is not fully equivalent to the vehicle data endpoint but provides important data in an efficient and economical manner. See [Cost Optimization Case Studies](https://developer.tesla.com/docs/fleet-api/billing-and-limits#cost-optimization-case-studies) for details of the cost savings available by using Fleet Telemetry.

## Server Setup

The Fleet Telemetry server must be running on a server exposed to the public internet. The [GitHub repository](https://github.com/teslamotors/fleet-telemetry) has source code and examples of running the server.

## Vehicle Setup

To configure a vehicle, confirm all pre-requisites are met. Then, send a [configure Fleet Telemetry](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-telemetry-config-create) request through the [vehicle-command](https://github.com/teslamotors/vehicle-command) HTTP proxy. The proxy will sign the configuration using the configured private key and forward the request to Fleet API.

### Prerequisites

For a vehicle to be able to stream data, a few conditions must be met:

- Vehicles must be running firmware version 2024.26 or later.
  - Applications configured with the legacy certificate signing process require firmware version 2023.20.6 or later.
  - Model S and Model X vehicles with Intel Atom car computers require firmware version 2025.20 or later.
- The [virtual key](https://developer.tesla.com/docs/fleet-api/virtual-keys/developer-guide) is paired with the vehicle.

#### Pairing a Key

To pair a key to the vehicle, direct the user to:

```
https://tesla.com/_ak/developer-domain.com
```

This will allow the user to add the key to their vehicle through the Tesla mobile app.

**Troubleshooting:**

- If receiving a message stating the user has not granted this third-party app access, ensure the user is logged into the Tesla app with the same email used when authorizing the third-party application.
- If receiving a message stating the application has not registered with Tesla, ensure the [register endpoint](https://developer.tesla.com/docs/fleet-api/endpoints/partner-endpoints#register) has been called for the region the user is located in. This error will also show if the application's public key is no longer available at the `/.well-known/` path on the domain used for application registration. This became a requirement [here](https://developer.tesla.com/docs/fleet-api/announcements#2024-02-02-public-key-must-remain-available-for-pairing-continuity).

### Configuring a Vehicle

Once all pre-requisites are met, use the [Fleet Telemetry configure](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-telemetry-config-create) endpoint to send the desired configuration to the vehicle. Configurations are signed and cannot be edited by Tesla. If a required authorization scope is revoked, making a configuration invalid, the configuration will be removed from the vehicle. A vehicle can be configured to stream data to five third-party applications at a time.

A full list of fields are available in the open source repository's [vehicle\_data.proto](https://github.com/teslamotors/fleet-telemetry/blob/main/protos/vehicle_data.proto) file.

Note: vehicle\_location scope is required for the following fields: Location, OriginLocation, DestinationLocation, DestinationName, RouteLine, GpsState, GpsHeading

[Configure Vehicle Endpoint](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-telemetry-config-create)

**Troubleshooting:**

- If a vehicle is configured and awake, but does not begin streaming, check the following:
  - Ensure the host and CA in your configuration is compatible with your server using [check\_server\_cert.sh](https://github.com/teslamotors/fleet-telemetry/blob/main/tools/check_server_cert.sh).
  - Ensure the application public key is present on the vehicle using the [fleet\_status](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-status) endpoint. Note: the key state reported in this endpoint may have some lag.

## System Behavior

Fleet Telemetry consists of two event loops:

1. The event collector gathers data in 500 millisecond buckets. Once 500 milliseconds has elapsed, all fields that have emitted values are delivered to the remote server.
2. Each field's value is only sent to the event collector once two conditions are met: interval\_seconds has elapsed since the field was last emitted and the field's value has changed.

**System state transitions:**

Assume the "**VehicleSpeed**" field is being streamed with `interval_seconds` set to `1`.

| Time | Event | Action |
| --- | --- | --- |
| 0ms | Process starts. | Begin listening for field changes. All fields are received shortly after startup. In this case, speed is received at 100ms. |
| 100ms | Receive speed of 0mph. | Immediately push to event collector since no value has been seen previously. |
| 500ms | Event collector loop triggers. | Vehicle speed is sent from event collector to remote server. |
| 600ms | Speed changes to 1mph. | The value is not pushed to event collector since interval\_seconds has not elapsed. |
| 1000ms | Event collector loop triggers. | No data is sent to remote server since no updated fields received. |
| 1100ms | Speed changes to 2mph. | The value is not pushed to event collector since interval\_seconds has not elapsed. The previous value of 1mph is discarded. |
| 1300ms | interval\_seconds has elapsed. | Immediately push data to event collector since speed has changed since last publish (from 0mph to 2mph). |
| 1500ms | Event collector loop triggers. | Speed of 2mph is sent. |
| 2000ms | Event collector loop triggers. | No data is sent to remote server since no updated fields received. |
| 2300ms | interval\_seconds has elapsed. | Nothing is pushed to the event collector since speed has not changed. |
| 2400ms | Speed changes to 3mph. | Immediately push to the event collector since interval\_seconds has already elapsed. |
| 2500ms | Event collector loop triggers. | Speed of 3mph is sent. |

**Failure handling:**

- Loss of connectivity: the vehicle will buffer 5000 messages which is at least 2,500 seconds of data. Once reconnected, all messages will be delivered.
- Server disconnect: the vehicle will buffer messages, as described above. It will attempt to reconnect in an exponential backoff with a maximum retry delay of 30 seconds.
- A vehicle's connectivity state can be monitored through Fleet Telemetry [connectivity events](https://github.com/teslamotors/fleet-telemetry?tab=readme-ov-file#detecting-vehicle-connectivity-changes).

## Example Configuration Pricing Analysis

This is a sample configuration which collects data from the most commonly used fields when building applications.

```json
{
    "fields": {
        "VehicleSpeed": { "interval_seconds": 10 },
        "Location": { "interval_seconds": 10 },
        "Soc": { "interval_seconds": 60 },
        "DoorState": { "interval_seconds": 1 },
        "Odometer": { "interval_seconds": 60 },
        "Locked": { "interval_seconds": 1 },
        "EstBatteryRange": { "interval_seconds": 60 },
        "ChargeAmps": { "interval_seconds": 1 },
        "DetailedChargeState": { "interval_seconds": 1 },
        "VehicleName": { "interval_seconds": 1 },
        "TpmsPressureFl": { "interval_seconds": 1 },
        "TpmsPressureFr": { "interval_seconds": 1 },
        "TpmsPressureRl": { "interval_seconds": 1 },
        "TpmsPressureRr": { "interval_seconds": 1 },
        "TpmsLastSeenPressureTimeFl": { "interval_seconds": 1 },
        "TpmsLastSeenPressureTimeFr": { "interval_seconds": 1 },
        "TpmsLastSeenPressureTimeRl": { "interval_seconds": 1 },
        "TpmsLastSeenPressureTimeRr": { "interval_seconds": 1 }
    }
}
```

During regular driving, a small subset of the desired fields are regularly streamed thanks to change based streaming:

- VehicleSpeed: 6 signals per minute
- Location: 6 signals per minute
- Soc: 1 signal per minute
- Odometer: 1 signal per minute
- EstBatteryRange: 1 signal per minute
- Remaining fields: not streamed regularly

This results in approximately 15 signals streamed per minute of driving, yielding a cost of $0.0001/minute or $0.006/hour.

The other fields are streamed on vehicle startup and infrequently as the value changes. For this estimation, generously assume each field is streamed 3 extra times per hour. This results in `18 * 3 = 54` additional signals, yielding a cost of $0.00036/hour.

For this basic configuration, an hour of driving would cost about $0.00636.

## Changelog

The vehicle publishes a Fleet Telemetry client version on connection and through the [fleet status](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-status) endpoint. This version can be used to identify the capabilities of a given vehicle.

- **1.0.0**
  - Firmware versions this change is introduced in:
    - 2025.2.6
    - 2024.45.32.20
  - New fields have been added, see [Available Data](https://developer.tesla.com/docs/fleet-api/fleet-telemetry/available-data) for latest fields.
  - A new configuration option `delivery_policy` has been introduced. When set to `latest`, the vehicle will resend data which is not acknowledged by the server. When data is resent, all un-acked data will be resent. This requires Fleet Telemetry server version 0.7.1 or later.
  - Location fields now support `minimum_delta`. Changes in distance are measured in meters.
  - The vehicle now publishes its Fleet Telemetry client version on connection and through the [fleet status](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints#fleet-status) endpoint.
- **1.1.0**
  - The `prefer_typed` configuration option has been removed. All data is now returned typed.
- **1.2.0**
  - This change is included in firmware version 2025.44.25.5.
  - Self Driving statistic fields have been added to Fleet Telemetry. The new field names are `MilesSinceReset` and `SelfDrivingMilesSinceReset`. Documentation is available on the [Available Data](https://developer.tesla.com/docs/fleet-api/fleet-telemetry/available-data) page. These fields are only available on HW4 vehicles.

---

## Available Data

Fleet Telemetry provides multiple types of data which reflect the realtime state of the vehicle.

### Vehicle Data

Vehicle data is sent every 500 milliseconds. The vehicles behavior for sending data is described in the System Behavior section above.

A protobuf definition file of these fields is available in the [fleet-telemetry Github repo](https://github.com/teslamotors/fleet-telemetry/blob/main/protos/vehicle_data.proto).

There are cases where a datum will return a value of `invalid: true` instead of an expected data type. This means the vehicle has entered a state where that signal cannot be accurately measured or is otherwise invalid.

Categories: Charging, Climate, Driving, Location, Media, Powertrain, Safety, Service, User Preference, Vehicle Configuration, Vehicle State

### Telemetry Fields Reference

| Field | Category | Type | Description |
| --- | --- | --- | --- |
| ACChargingEnergyIn | Charging | real | The amount of energy in kWh added during an AC charging session. This is measured from the charger. This field should be ignored during DC charging. |
| ACChargingPower | Charging | real | Total AC charger input power. |
| AutoSeatClimateLeft | Climate | boolean | If the left front seat has auto seat climate enabled. |
| AutoSeatClimateRight | Climate | boolean | If the right front seat has auto seat climate enabled. |
| AutomaticBlindSpotCamera | Safety | boolean | Indicates whether the blind spot camera is enabled. |
| AutomaticEmergencyBrakingOff | Safety | boolean | Indicates whether automatic emergency braking is disabled. |
| BMSState | Charging | BMSStateValue enum | BMS operating state. |
| BatteryHeaterOn | Charging | boolean | If the battery is actively heating itself. This may be done in cold weather or when preconditioning for supercharging. This field is not available on Pre-2021 Model S/X. |
| BatteryLevel | Charging | real | The state of charge of the vehicle, as a percent of total battery capacity. |
| BlindSpotCollisionWarningChime | Safety | boolean | If the blindspot collision warning chime is enabled. |
| BmsFullchargecomplete | Charging | boolean | Indicates BMS is fully charged. |
| BrakePedal | Driving | boolean | Status of the brake pedal. |
| BrakePedalPos | Driving | real | Master cylinder pressure measured in the ESP. |
| BrickVoltageMax | Charging | integer | Brick voltage maximum. |
| BrickVoltageMin | Charging | integer | Brick voltage minimum. |
| CabinOverheatProtectionMode | Climate | CabinOverheatProtectionModeState enum | The mode of cabin overheat protection. |
| CabinOverheatProtectionTemperatureLimit | Climate | CabitOverheatProtectionTempLimit enum | The temperature limit of cabin overheat protection, represented as low, medium, or high. |
| CarType | Vehicle Configuration | enum | The model of the vehicle. |
| CenterDisplay | Vehicle State | DisplayState enum | The state of the center display. |
| ChargeAmps | Charging | real | AC charger's sensed input line current. |
| ChargeCurrentRequest | Charging | integer | The requested amps to charge the vehicle. |
| ChargeCurrentRequestMax | Charging | integer | The maximum available amps available to charge. |
| ChargeEnableRequest | Charging | boolean | If charging is enabled. |
| ChargeLimitSoc | Charging | integer | The state of charge at which charging will terminate, as a percentage of battery capacity. |
| ChargePort | Charging | ChargePortValue enum | The type of charge port installed. |
| ChargePortColdWeatherMode | Charging | boolean | Indicates whether the charge port is in cold weather mode. |
| ChargePortDoorOpen | Charging | boolean | Indicates whether the charge port door is open based only on the door potentiometer. |
| ChargePortLatch | Charging | ChargePortLatchValue enum | Sensed state of the charge port latch. Early Model 3 vehicles will not latch in cold weather (below 5 degrees Celsius). |
| ChargeRateMilePerHour | Charging | real | The number of miles being added per hour of charging, given the current charge rate. |
| ChargeState | Charging | string | The non-detailed charge state of the vehicle. See DetailedChargeState for detailed charge state data. |
| ChargerPhases | Charging | integer | The number of phases available from the connected charger. |
| ChargerVoltage | Charging | real | RMS value of AC charger's sensed input voltage. This field changes frequently, even when not charging. It is recommended to set minimum\_delta, which is available on firmware version 2024.44.32 and later. Beginning with firmware version 2025.2.6, minimum\_delta is set to 0.3 by default. |
| ChargingCableType | Charging | CableType enum | The type of charging cable connected to the vehicle. If no charging cable is present, Invalid will be returned. |
| ClimateKeeperMode | Climate | ClimateKeeperModeState enum | The climate keeper mode. |
| ClimateSeatCoolingFrontLeft | Climate | integer | The seat cooling level requested by the front left seat. |
| ClimateSeatCoolingFrontRight | Climate | Integer | The seat cooling level requested by the front right seat. |
| CruiseFollowDistance | Safety | FollowDistance enum | The following distance selected in vehicle controls. |
| CruiseSetSpeed | Driving | real | Cruise control set point. |
| CurrentLimitMph | Vehicle State | real | The maximum speed the vehicle is allowed to travel. |
| DCChargingEnergyIn | Charging | real | The amount of energy in kWh added during a charging session. This is measured at the battery. It can be relied upon for both AC and DC charging. |
| DCChargingPower | Charging | real | The kilowatts added during a DC charging session. |
| DCDCEnable | Charging | boolean | The state of the PCS's DCDC enable line. |
| DefrostForPreconditioning | Climate | boolean | If the vehicle is defrosting due to preconditioning. |
| DefrostMode | Climate | DefrostModeState enum | The state of the vehicle defrost. |
| DestinationLocation | Location | Location | The coordinates of the current navigation route's destination. If no navigation destination is set, Invalid will be returned. |
| DestinationName | Location | string | The name of the active navigation destination. If no destination is present, Invalid will be reported. |
| DetailedChargeState | Charging | DetailedChargeStateValue enum | The detailed charge state, rather than ChargeState which provides little detail. This field is added in firmware version 2024.38. |
| DiAxleSpeedF | Powertrain | real | Front drive inverter motor speed normalized at axle level. |
| DiAxleSpeedR | Powertrain | real | Rear drive inverter motor speed normalized at axle level. |
| DiAxleSpeedREL | Powertrain | real | Rear Left drive inverter motor speed normalized at axle level. |
| DiAxleSpeedRER | Powertrain | real | Rear Right drive inverter motor speed normalized at axle level. |
| DiHeatsinkTF | Powertrain | real | Front drive inverter heatsink temperature. |
| DiHeatsinkTR | Powertrain | real | Rear drive inverter heatsink temperature. |
| DiHeatsinkTREL | Powertrain | real | Rear left drive inverter heatsink temperature. |
| DiHeatsinkTRER | Powertrain | real | Rear right drive inverter heatsink temperature. |
| DiInverterTF | Powertrain | real | Front drive inverter measured outlet temperature. |
| DiInverterTR | Powertrain | real | Rear drive inverter measured outlet temperature. |
| DiInverterTREL | Powertrain | real | Rear left drive inverter measured outlet temperature. |
| DiInverterTRER | Powertrain | real | Rear right drive inverter measured outlet temperature. |
| DiMotorCurrentF | Powertrain | real | Front drive inverter motor current. |
| DiMotorCurrentR | Powertrain | real | Rear drive inverter motor current. |
| DiMotorCurrentREL | Powertrain | real | Rear Left drive inverter motor current. |
| DiMotorCurrentRER | Powertrain | real | Rear Right drive inverter motor current. |
| DiSlaveTorqueCmd | Powertrain | real | Torque command to secondary drive unit. |
| DiStateF | Powertrain | DriveInverterState enum | Front drive inverter state. |
| DiStateR | Powertrain | DriveInverterState enum | Rear drive inverter state. |
| DiStateREL | Powertrain | DriveInverterState enum | Rear Left drive inverter state. |
| DiStateRER | Powertrain | DriveInverterState enum | Rear Right drive inverter state. |
| DiStatorTempF | Powertrain | real | Front Drive Unit stator temperature. |
| DiStatorTempR | Powertrain | real | Rear Drive Unit stator temperature. |
| DiStatorTempREL | Powertrain | real | Rear Left Drive Unit stator temperature. |
| DiStatorTempRER | Powertrain | real | Rear Right Drive Unit stator temperature. |
| DiTorqueActualF | Powertrain | real | Actual torque the front drive unit is controlling to referred to the axle/wheel. |
| DiTorqueActualR | Powertrain | real | Actual torque the rear drive unit is controlling to referred to the axle/wheel. |
| DiTorqueActualREL | Powertrain | real | Actual torque the rear left drive unit is controlling to referred to the axle/wheel. |
| DiTorqueActualRER | Powertrain | real | Actual torque the rear right drive unit is controlling to referred to the axle/wheel. |
| DiTorquemotor | Powertrain | real | Torque commanded to the drive unit, referred to the axle/wheel. |
| DiVBatF | Powertrain | real | Front drive inverter measured battery voltage. |
| DiVBatR | Powertrain | real | Rear drive inverter measured battery voltage. |
| DiVBatREL | Powertrain | real | Rear left drive inverter measured battery voltage. |
| DiVBatRER | Powertrain | real | Rear right drive inverter measured battery voltage. |
| DoorState | Vehicle State | string | The doors which are currently open. This field has passenger front and driver rear doors swapped in firmware versions prior to 2024.44.32. |
| DriveRail | Driving | boolean | On/Off drive power state. All ECUs related to drive are ready/powered. Typically means brake pedal is pressed + key authenticated or driving. |
| DriverSeatBelt | Safety | boolean | Indication that the driver has unbuckled their seat belt. |
| DriverSeatOccupied | Vehicle State | boolean | Driver presence, determined by combination of sources depending on platform. |
| EfficiencyPackage | Vehicle Configuration | string | The efficiency package of the vehicle. This is returned as a string since possible values vary by vehicle model and platform. |
| EmergencyLaneDepartureAvoidance | Safety | boolean | If emergence lane keep assist is enabled. |
| EnergyRemaining | Charging | real | The nominal energy remaining in the battery pack, measured in kWh. |
| EstBatteryRange | Charging | real | The estimated range of the vehicle given its current state of charge. Takes driving conditions into account. |
| EstimatedHoursToChargeTermination | Charging | real | The number of hours until reaching the desired state of charge. Desired state of charge is defined by ChargeLimitSoc. |
| EuropeVehicle | Vehicle Configuration | boolean | If this vehicle is classified as a Europe vehicle. |
| ExpectedEnergyPercentAtTripArrival | Charging | real | The expected energy percentage upon arriving at destination. If no navigation destination is set, Invalid will be returned. |
| ExteriorColor | Vehicle Configuration | string | The exterior color of the vehicle. |
| FastChargerPresent | Charging | boolean | Is a fast charger is present. |
| FastChargerType | Charging | FastCharger enum | The type of fast charger connected to the vehicle. |
| FdWindow | Vehicle State | WindowState enum | The state of the front driver window. |
| ForwardCollisionWarning | Safety | ForwardCollisionSensitivity enum | The forward collision sensitivity selected in vehicle settings. |
| FpWindow | Vehicle State | WindowState enum | The state of the front passenger window. |
| Gear | Driving | ShiftState enum | Detects the current operating gear reported by the drive inverter. |
| GpsHeading | Location | real | The orientation of the vehicle. 0 represents North, 90 represents East, etc. |
| GpsState | Location | boolean | If GPS lock is acquired. |
| GuestModeEnabled | Vehicle State | boolean | If guest mode is enabled. |
| GuestModeMobileAccessState | Vehicle State | GuestModeMobileAccess enum | The state of guest mode. |
| HomelinkDeviceCount | Vehicle State | integer | The number of nearby homelink devices. |
| HomelinkNearby | Vehicle State | boolean | If a homelink device is nearby. |
| HvacACEnabled | Climate | boolean | If AC is enabled. |
| HvacAutoMode | Climate | HvacAutoModeState enum | The state of HVAC auto mode. |
| HvacFanSpeed | Climate | integer | The HVAC fan speed. |
| HvacFanStatus | Climate | integer | Cabin airflow blower set speed segment. |
| HvacLeftTemperatureRequest | Climate | real | The requested temperature for the left front side of the vehicle. Reported in celsius. This differs slightly from the equivalent vehicle\_data fields as it is based on the side of the vehicle instead of passenger/driver. |
| HvacPower | Climate | HvacPowerState enum | The power state of the HVAC system. |
| HvacRightTemperatureRequest | Climate | real | The requested temperature for the right front side of the vehicle. Reported in celsius. This differs slightly from the equivalent vehicle\_data fields as it is based on the side of the vehicle instead of passenger/driver. |
| HvacSteeringWheelHeatAuto | Climate | boolean | If the steering wheel heat is set to auto. |
| HvacSteeringWheelHeatLevel | Climate | integer | The level of steering wheel heat. |
| Hvil | Powertrain | HvilStatus enum | The state of the high voltage interlock. |
| IdealBatteryRange | Charging | real | The current range of the vehicle, assuming ideal conditions (speed, weather, etc). |
| InsideTemp | Climate | real | Estimated temperature of the cabin (in Celsius). This field frequently changes in small increments and setting a minimum delta is recommended. |
| IsolationResistance | Service | real | Resistance between HV bus and chassis. |
| LaneDepartureAvoidance | Safety | LaneAssistLevel enum | The lane assist level selected in vehicle settings. |
| LateralAcceleration | Driving | real | The lateral acceleration of the vehicle measured in m/s^2. |
| LifetimeEnergyUsed | Charging | real | Total energy-lost kWh count during discharging. |
| LifetimeEnergyUsedDrive | Driving | real | Energy (in kWh) discharged from the battery packs while the vehicle is in a drive power state. Semi-truck only. |
| LightsHazardsActive | Vehicle State | boolean | If the vehicle's hazard lights are activated. |
| LightsHighBeams | Vehicle State | boolean | If the vehicle's high beams are activated. |
| LightsTurnSignal | Vehicle State | TurnSignalState enum | The state of turn signals. Left, right, both, none. |
| LocatedAtFavorite | Location | boolean | If the vehicle is located at a favorite location of the active driver profile. |
| LocatedAtHome | Location | boolean | If the vehicle is located at the active driver profile's saved home location. |
| LocatedAtWork | Location | boolean | If the vehicle is located at the active driver profile's saved work location. |
| Location | Location | LocationValue enum | The latitude and longitude of the vehicle. Beginning with firmware version 2025.2.6, specifying minimum delta for location values is possible. Changes in distance are measured in meters. |
| Locked | Safety | boolean | If the vehicle is locked. |
| LongitudinalAcceleration | Driving | real | The longitudinal acceleration of the vehicle measured in m/s^2. |
| MediaAudioVolume | Media | real | The volume of in-cabin audio measured from 0-11. |
| MediaAudioVolumeIncrement | Media | real | The size of volume increments or decrements. |
| MediaAudioVolumeMax | Media | real | The maximum volume available to be selected. |
| MediaNowPlayingAlbum | Media | string | The album of the current track. |
| MediaNowPlayingArtist | Media | string | The artist of the current track. |
| MediaNowPlayingDuration | Media | integer | The length of the current track measured in milliseconds. For radio stations which do not have a duration, 18000000 is reported. |
| MediaNowPlayingElapsed | Media | integer | The playback position in the current track, measured in milliseconds. The value returned while listening to a radio station may be nonsensical. |
| MediaNowPlayingStation | Media | string | The station playing media. |
| MediaNowPlayingTitle | Media | string | The title of the current track. |
| MediaPlaybackSource | Media | string | The source actively being used for playing media. |
| MediaPlaybackStatus | Media | MediaStatus enum | The state of media playback. |
| MilesSinceReset | Safety | real | The total number of miles driven since the Self-Driving statistics were reset. A reset may occur for certain software updates, car computer replacement, factory reset, or other triggers. This field is only available on HW4 vehicles running firmware version 2025.44.25.5 or later. |
| MilesToArrival | Location | real | The miles until arriving at the navigation destination. If no navigation destination is set, Invalid will be returned. |
| MinutesToArrival | Location | real | The minutes until arriving at the navigation destination. If no navigation destination is set, Invalid will be returned. |
| ModuleTempMax | Charging | integer | The maximum thermistor temperature. |
| ModuleTempMin | Charging | integer | The minimum thermistor temperature. |
| NotEnoughPowerToHeat | Charging | boolean | If the battery does not have enough power available to heat itself. |
| NumBrickVoltageMax | Charging | integer | Brick number with maximum voltage (1 indexed). |
| NumBrickVoltageMin | Charging | integer | Brick number with minimum voltage (1 indexed). |
| NumModuleTempMax | Charging | integer | The max thermistor temperature module ID. |
| NumModuleTempMin | Charging | integer | The min thermistor temperature module ID. |
| Odometer | Vehicle State | real | The number of miles the vehicle has driven. Beginning with firmware version 2025.2.6, the minimum delta for Odometer is set to 0.1 by default. |
| OffroadLightbarPresent | Vehicle Configuration | boolean | Report whether the offroad light bar is detected. |
| OriginLocation | Location | enum | The coordinates of the current navigation route's origin. |
| OutsideTemp | Climate | real | Filtered ambient temperature based on vehicle speed. |
| PackCurrent | Charging | real | Current measured at the HV contactors of the HV battery. |
| PackVoltage | Charging | real | Voltage measured on the battery side of the HV contactors. |
| PairedPhoneKeyAndKeyFobQty | Vehicle State | integer | The number of phone keys and key fobs paired to the vehicle. |
| PassengerSeatBelt | Safety | boolean | This field improperly reports if the 2nd row center seat belt is buckled. |
| PedalPosition | Driving | real | The position of the accelerator pedal. |
| PinToDriveEnabled | Safety | boolean | If pin to drive mode is enabled. Pin to drive requires entering a pin before shifting the vehicle out of park. |
| PowershareHoursLeft | Charging | integer | The number of hours remaining through Powershare. |
| PowershareInstantaneousPowerKW | Charging | real | Displays the current AC real power output from Power Conversion System 2 (PCS2) in Vehicle-to-Everything (V2X) mode. A positive value indicates battery discharge (power flowing out of the battery). |
| PowershareStatus | Charging | PowershareState enum | The state of Powershare. |
| PowershareStopReason | Charging | PowershareStopReasonStatus enum | The reason Powershare has stopped. |
| PowershareType | Charging | PowershareTypeStatus enum | The type of Powershare currently active. |
| PreconditioningEnabled | Charging | boolean | If the vehicle is preconditioning. |
| RatedRange | Charging | real | The officially rated range of the vehicle given its current state of charge. |
| RdWindow | Vehicle State | WindowState enum | The state of the rear driver window. |
| RearDefrostEnabled | Climate | boolean | If rear defrost is enabled. |
| RearDisplayHvacEnabled | Climate | boolean | If HVAC is enabled on the rear display. |
| RearSeatHeaters | Vehicle Configuration | string | The rear seat heater package installed on the vehicle. |
| RemoteStartEnabled | Vehicle Configuration | boolean | If the vehicle is being driven without a physical key. |
| RightHandDrive | Vehicle Configuration | boolean | If the vehicle is a right hand drive vehicle. |
| RoofColor | Vehicle Configuration | string | The color of the roof. |
| RouteLastUpdated | Location | timestamp | This field is broken and does not return data. |
| RouteLine | Location | string | A base64 encoded polyline of the active navigation route. To extract coordinates, decode the base64 and use Google's polyline decoding algorithm. Precision 6 is used. |
| RouteTrafficMinutesDelay | Driving | real | The number of minutes delay on the active navigation route. |
| RpWindow | Vehicle State | WindowState enum | The state of the rear passenger window. |
| ScheduledChargingMode | Charging | ScheduledChargingModeValue enum | The mode for scheduled charging. |
| ScheduledChargingPending | Charging | boolean | If a charge session is scheduled. |
| ScheduledChargingStartTime | Charging | timestamp | The time charging is scheduled to begin. Timestamp fields report incorrectly. Treating the reported value as Pacific Time will yield the date and time in the vehicle's timezone. |
| SeatHeaterLeft | Climate | integer | The level of the front left seat heater. Values range from 0 (off) to 3 (high). |
| SeatHeaterRearCenter | Climate | integer | The level of the rear center seat heater. Values range from 0 (off) to 3 (high). |
| SeatHeaterRearLeft | Climate | integer | The level of the rear left seat heater. Values range from 0 (off) to 3 (high). |
| SeatHeaterRearRight | Climate | integer | The level of the rear right seat heater. Values range from 0 (off) to 3 (high). |
| SeatHeaterRight | Climate | integer | The level of the right seat heater. Values range from 0 (off) to 3 (high). |
| SeatVentEnabled | Climate | boolean | If front seat ventilation is enabled. |
| SelfDrivingMilesSinceReset | Safety | real | The total number of miles driven using Full Self-Driving since the Self-Driving statistics were reset. A reset may occur for certain software updates, car computer replacement, factory reset, or other triggers. This field requires minimum\_delta to be explicitly set to a value >= 1 and is only available on HW4 vehicles running firmware version 2025.44.25.5 or later. |
| SemitruckPassengerSeatFoldPosition | Vehicle State | enum | Status of the Semi passenger seat position. |
| SemitruckTpmsPressureRe1L0 | Service | real | The last measured tire pressure of the Semi's middle axle left tire(s) in bar. L0 and L1 report measurements from one tire each from the dually. |
| SemitruckTpmsPressureRe1L1 | Service | real | The last measured tire pressure of the Semi's middle axle left tire(s) in bar. L0 and L1 report measurements from one tire each from the dually. |
| SemitruckTpmsPressureRe1R0 | Service | real | The last measured tire pressure of the Semi's middle axle right tire(s) in bar. R0 and R1 report measurements from one tire each from the dually. |
| SemitruckTpmsPressureRe1R1 | Service | real | The last measured tire pressure of the Semi's middle axle right tire(s) in bar. R0 and R1 report measurements from one tire each from the dually. |
| SemitruckTpmsPressureRe2L0 | Service | real | The last measured tire pressure of the Semi's rear axle left tire(s) in bar. L0 and L1 report measurements from one tire each from the dually. |
| SemitruckTpmsPressureRe2L1 | Service | real | The last measured tire pressure of the Semi's rear axle left tire(s) in bar. L0 and L1 report measurements from one tire each from the dually. |
| SemitruckTpmsPressureRe2R0 | Service | real | The last measured tire pressure of the Semi's rear axle right tire(s) in bar. R0 and R1 report measurements from one tire each from the dually. |
| SemitruckTpmsPressureRe2R1 | Service | real | The last measured tire pressure of the Semi's rear axle right tire(s) in bar. R0 and R1 report measurements from one tire each from the dually. |
| SemitruckTractorParkBrakeStatus | Vehicle State | enum | The state of the Semi's tractor park brake. |
| SemitruckTrailerParkBrakeStatus | Vehicle State | enum | The state of the Semi's trailer park brake. |
| SentryMode | Vehicle State | SentryModeState enum | The current state of sentry mode. |
| ServiceMode | Vehicle State | boolean | If service mode is enabled. |
| Setting24HourTime | User Preference | boolean | If 24 hour time is preferred for displaying time. |
| SettingChargeUnit | User Preference | ChargeUnitPreference enum | The preferred unit for displaying charge range. |
| SettingDistanceUnit | User Preference | DistanceUnit enum | The units the vehicle uses when displaying distance. |
| SettingTemperatureUnit | User Preference | TemperatureUnit enum | The preferred unit for displaying temperature data. |
| SettingTirePressureUnit | User Preference | PressureUnit enum | The preferred unit for displaying pressure data. |
| Soc | Charging | real | The usable state of charge of the vehicle, as a percent of total battery capacity. |
| SoftwareUpdateDownloadPercentComplete | Vehicle State | integer | The percent of the software update that has been downloaded. Note: during the download of one software update, this value will go from 0-100% multiple times. |
| SoftwareUpdateExpectedDurationMinutes | Vehicle State | integer | The number of minutes a software update is estimated to take. |
| SoftwareUpdateInstallationPercentComplete | Vehicle State | integer | The percent a software update has finished installing. Vehicles will not remain connected to Fleet Telemetry for the entire duration of a software update. |
| SoftwareUpdateScheduledStartTime | Vehicle State | long | The time a software update is scheduled to begin installing. Timestamp fields report incorrectly. Treating the reported value as Pacific Time will yield the date and time in the vehicle's timezone. |
| SoftwareUpdateVersion | Vehicle State | string | The version of an available software update. |
| SpeedLimitMode | Vehicle State | boolean | If speed limit mode is enabled. |
| SpeedLimitWarning | Safety | SpeedAssistLevel enum | The speed assist level selected in vehicle settings. |
| SunroofInstalled | Vehicle Configuration | SunroofInstalledState enum | The installation state of a sunroof. |
| SuperchargerSessionTripPlanner | Charging | boolean | If the current supercharging session is part of a trip plan. |
| TimeToFullCharge | Charging | real | The number of hours until charging is complete. If the charge session is part of a trip, this is the time until ready to continue. Otherwise, this is time until the user set limit (specified by ChargeLimitSoc). |
| TonneauOpenPercent | Vehicle State | real | The percent the Cybertruck's tonneau cover is open. |
| TonneauPosition | Vehicle State | TonneauPositionState enum | The state of the Cybertruck's tonneau. |
| TonneauTentMode | Vehicle State | TonneauTentModeState enum | State of the Cybertruck's tonneau in relationship to tent mode. |
| TpmsHardWarnings | Service | TireLocation enum | Indicates a tire's pressure needs to be inspected and is severely out of nominal range. |
| TpmsLastSeenPressureTimeFl | Service | timestamp | The time the front left tire's pressure was last measured. Timestamp fields report incorrectly. Treating the reported value as Pacific Time will yield the date and time in the vehicle's timezone. |
| TpmsLastSeenPressureTimeFr | Service | timestamp | The time the front right tire's pressure was last measured. Timestamp fields report incorrectly. Treating the reported value as Pacific Time will yield the date and time in the vehicle's timezone. |
| TpmsLastSeenPressureTimeRl | Service | timestamp | The time the rear left tire's pressure was last measured. Timestamp fields report incorrectly. Treating the reported value as Pacific Time will yield the date and time in the vehicle's timezone. |
| TpmsLastSeenPressureTimeRr | Service | timestamp | The time the rear right tire's pressure was last measured. Timestamp fields report incorrectly. Treating the reported value as Pacific Time will yield the date and time in the vehicle's timezone. |
| TpmsPressureFl | Service | real | The last measured tire pressure of the front left tire in bar. |
| TpmsPressureFr | Service | real | The last measured tire pressure of the front right tire in bar. |
| TpmsPressureRl | Service | real | The last measured tire pressure of the rear left tire in bar. Not relevant for Semi-trucks. |
| TpmsPressureRr | Service | real | The last measured tire pressure of the rear right tire in bar. Not relevant for Semi-trucks. |
| TpmsSoftWarnings | Service | TireLocation enum | Indicates a tire's pressure needs to be inspected and is slightly out of nominal range. |
| Trim | Vehicle Configuration | string | The trim of the vehicle. |
| ValetModeEnabled | Vehicle State | boolean | If valet mode is enabled. |
| VehicleName | Vehicle Configuration | string | The nickname of the vehicle. |
| VehicleSpeed | Driving | real | The speed of the vehicle is miles per hour. |
| Version | Vehicle Configuration | string | The current firmware version of the vehicle. In firmware versions earlier than 2024.44, this field returned the version of an available software update. This data is available through SoftwareUpdateVersion. |
| WheelType | Vehicle Configuration | string | The type of wheel installed on the vehicle. |
| WiperHeatEnabled | Climate | boolean | If the wiper heater are turned on. |

### Telemetry Fields with Vehicle Data Equivalents

| Field | Category | Type | Vehicle Data Equivalent | Description |
| --- | --- | --- | --- | --- |
| ACChargingPower | Charging | real | charge\_state.charger\_power | Total AC charger input power. |
| AutoSeatClimateLeft | Climate | boolean | climate\_state.auto\_seat\_climate\_left | If the left front seat has auto seat climate enabled. |
| AutoSeatClimateRight | Climate | boolean | climate\_state.auto\_seat\_climate\_right | If the right front seat has auto seat climate enabled. |
| BatteryHeaterOn | Charging | boolean | climate\_state.battery\_heater\_on | If the battery is actively heating itself. |
| BatteryLevel | Charging | real | charge\_state.battery\_level | The state of charge of the vehicle, as a percent of total battery capacity. |
| CabinOverheatProtectionMode | Climate | CabinOverheatProtectionModeState enum | climate\_state.cabin\_overheat\_protection | The mode of cabin overheat protection. |
| CabinOverheatProtectionTemperatureLimit | Climate | CabitOverheatProtectionTempLimit enum | climate\_state.cop\_activation\_temperature | The temperature limit of cabin overheat protection. |
| CarType | Vehicle Configuration | enum | vehicle\_config.car\_type | The model of the vehicle. |
| CenterDisplay | Vehicle State | DisplayState enum | vehicle\_state.center\_display\_state | The state of the center display. |
| ChargeAmps | Charging | real | charge\_state.charger\_actual\_current | AC charger's sensed input line current. |
| ChargeCurrentRequest | Charging | integer | charge\_state.charge\_current\_request | The requested amps to charge the vehicle. |
| ChargeCurrentRequestMax | Charging | integer | charge\_state.charge\_current\_request\_max | The maximum available amps available to charge. |
| ChargeEnableRequest | Charging | boolean | charge\_state.charge\_enable\_request | If charging is enabled. |
| ChargeLimitSoc | Charging | integer | charge\_state.charge\_limit\_soc | The state of charge at which charging will terminate. |
| ChargePort | Charging | ChargePortValue enum | vehicle\_config.charge\_port\_type | The type of charge port installed. |
| ChargePortColdWeatherMode | Charging | boolean | charge\_state.charge\_port\_cold\_weather\_mode | Indicates whether the charge port is in cold weather mode. |
| ChargePortDoorOpen | Charging | boolean | charge\_state.charge\_port\_door\_open | Indicates whether the charge port door is open. |
| ChargePortLatch | Charging | ChargePortLatchValue enum | charge\_state.charge\_port\_latch | Sensed state of the charge port latch. |
| ChargeRateMilePerHour | Charging | real | charge\_state.charge\_rate | The number of miles being added per hour of charging. |
| ChargerPhases | Charging | integer | charge\_state.charger\_phases | The number of phases available from the connected charger. |
| ChargerVoltage | Charging | real | charge\_state.charger\_voltage | RMS value of AC charger's sensed input voltage. |
| ChargingCableType | Charging | CableType enum | charge\_state.conn\_charge\_cable | The type of charging cable connected to the vehicle. |
| ClimateKeeperMode | Climate | ClimateKeeperModeState enum | climate\_state.climate\_keeper\_mode | The climate keeper mode. |
| ClimateSeatCoolingFrontLeft | Climate | integer | climate\_state.seat\_fan\_front\_left | The seat cooling level requested by the front left seat. |
| ClimateSeatCoolingFrontRight | Climate | Integer | climate\_state.seat\_fan\_front\_right | The seat cooling level requested by the front right seat. |
| CurrentLimitMph | Vehicle State | real | vehicle\_state.speed\_limit\_mode.current\_limit\_mph | The maximum speed the vehicle is allowed to travel. |
| DCChargingEnergyIn | Charging | real | charge\_state.charge\_energy\_added | The amount of energy in kWh added during a charging session. |
| DCChargingPower | Charging | real | charge\_state.charger\_power | The kilowatts added during a DC charging session. |
| DefrostMode | Climate | DefrostModeState enum | climate\_state.defrost\_mode | The state of the vehicle defrost. |
| DestinationLocation | Location | Location | drive\_state.active\_route\_latitude, drive\_state.active\_route\_longitude | The coordinates of the current navigation route's destination. |
| DestinationName | Location | string | drive\_state.active\_route\_destination | The name of the active navigation destination. |
| DoorState | Vehicle State | string | vehicle\_state.df, vehicle\_state.dr, vehicle\_state.pf, vehicle\_state.pr, vehicle\_state.ft, vehicle\_state.rt | The doors which are currently open. |
| EfficiencyPackage | Vehicle Configuration | string | vehicle\_config.efficiency\_package | The efficiency package of the vehicle. |
| EstBatteryRange | Charging | real | charge\_state.est\_battery\_range | The estimated range of the vehicle given its current state of charge. |
| EuropeVehicle | Vehicle Configuration | boolean | vehicle\_config.eu\_vehicle | If this vehicle is classified as a Europe vehicle. |
| ExpectedEnergyPercentAtTripArrival | Charging | real | drive\_state.active\_route\_energy\_at\_arrival | The expected energy percentage upon arriving at destination. |
| ExteriorColor | Vehicle Configuration | string | vehicle\_config.exterior\_color | The exterior color of the vehicle. |
| FastChargerPresent | Charging | boolean | charge\_state.fast\_charger\_present | Is a fast charger is present. |
| FastChargerType | Charging | FastCharger enum | charge\_state.fast\_charger\_type | The type of fast charger connected to the vehicle. |
| FdWindow | Vehicle State | WindowState enum | vehicle\_state.fd\_window | The state of the front driver window. |
| FpWindow | Vehicle State | WindowState enum | vehicle\_state.fp\_window | The state of the front passenger window. |
| Gear | Driving | ShiftState enum | drive\_state.shift\_state | Detects the current operating gear. |
| GpsHeading | Location | real | drive\_state.heading | The orientation of the vehicle. |
| HomelinkDeviceCount | Vehicle State | integer | vehicle\_state.homelink\_nearby | The number of nearby homelink devices. |
| HomelinkNearby | Vehicle State | boolean | vehicle\_state.homelink\_device\_count | If a homelink device is nearby. |
| HvacAutoMode | Climate | HvacAutoModeState enum | climate\_state.hvac\_auto\_request | The state of HVAC auto mode. |
| HvacFanStatus | Climate | integer | climate\_state.fan\_status | Cabin airflow blower set speed segment. |
| HvacLeftTemperatureRequest | Climate | real | climate\_state.driver\_temp\_setting, climate\_state.passenger\_temp\_setting | The requested temperature for the left front side of the vehicle. |
| HvacPower | Climate | HvacPowerState enum | climate\_state.is\_climate\_on | The power state of the HVAC system. |
| HvacRightTemperatureRequest | Climate | real | climate\_state.driver\_temp\_setting, climate\_state.passenger\_temp\_setting | The requested temperature for the right front side of the vehicle. |
| HvacSteeringWheelHeatAuto | Climate | boolean | climate\_state.auto\_steering\_wheel\_heat | If the steering wheel heat is set to auto. |
| HvacSteeringWheelHeatLevel | Climate | integer | climate\_state.steering\_wheel\_heat\_level | The level of steering wheel heat. |
| InsideTemp | Climate | real | climate\_state.inside\_temp | Estimated temperature of the cabin (in Celsius). |
| Location | Location | LocationValue enum | drive\_state.latitude, drive\_state.longitude | The latitude and longitude of the vehicle. |
| Locked | Safety | boolean | vehicle\_state.locked | If the vehicle is locked. |
| MediaAudioVolume | Media | real | media\_info.audio\_volume | The volume of in-cabin audio measured from 0-11. |
| MediaAudioVolumeIncrement | Media | real | media\_info.audio\_volume\_increment | The size of volume increments or decrements. |
| MediaAudioVolumeMax | Media | real | media\_info.audio\_volume\_max | The maximum volume available to be selected. |
| MediaNowPlayingAlbum | Media | string | media\_info.now\_playing\_album | The album of the current track. |
| MediaNowPlayingArtist | Media | string | media\_info.now\_playing\_artist | The artist of the current track. |
| MediaNowPlayingDuration | Media | integer | media\_info.now\_playing\_duration | The length of the current track measured in milliseconds. |
| MediaNowPlayingElapsed | Media | integer | media\_info.now\_playing\_elapsed | The playback position in the current track, measured in milliseconds. |
| MediaNowPlayingStation | Media | string | media\_info.now\_playing\_station | The station playing media. |
| MediaNowPlayingTitle | Media | string | media\_info.now\_playing\_title | The title of the current track. |
| MediaPlaybackSource | Media | string | media\_info.now\_playing\_source | The source actively being used for playing media. |
| MediaPlaybackStatus | Media | MediaStatus enum | media\_info.media\_playback\_status | The state of media playback. |
| MilesToArrival | Location | real | drive\_state.active\_route\_miles\_to\_arrival | The miles until arriving at the navigation destination. |
| MinutesToArrival | Location | real | drive\_state.active\_route\_minutes\_to\_arrival | The minutes until arriving at the navigation destination. |
| NotEnoughPowerToHeat | Charging | boolean | charge\_state.not\_enough\_power\_to\_heat | If the battery does not have enough power available to heat itself. |
| Odometer | Vehicle State | real | vehicle\_state.odometer | The number of miles the vehicle has driven. |
| OutsideTemp | Climate | real | climate\_state.outside\_temp | Filtered ambient temperature based on vehicle speed. |
| PreconditioningEnabled | Charging | boolean | charge\_state.preconditioning\_enabled | If the vehicle is preconditioning. |
| RatedRange | Charging | real | charge\_state.battery\_range | The officially rated range of the vehicle given its current state of charge. |
| RdWindow | Vehicle State | WindowState enum | vehicle\_state.rd\_window | The state of the rear driver window. |
| RearDefrostEnabled | Climate | boolean | climate\_state.is\_rear\_defroster\_on | If rear defrost is enabled. |
| RearSeatHeaters | Vehicle Configuration | string | vehicle\_config.rear\_seat\_heaters | The rear seat heater package installed on the vehicle. |
| RemoteStartEnabled | Vehicle Configuration | boolean | vehicle\_state.remote\_start\_enabled | If the vehicle is being driven without a physical key. |
| RightHandDrive | Vehicle Configuration | boolean | vehicle\_config.rhd | If the vehicle is a right hand drive vehicle. |
| RoofColor | Vehicle Configuration | string | vehicle\_config.roof\_color | The color of the roof. |
| RouteTrafficMinutesDelay | Driving | real | drive\_state.active\_route\_traffic\_minutes\_delay | The number of minutes delay on the active navigation route. |
| RpWindow | Vehicle State | WindowState enum | vehicle\_state.rp\_window | The state of the rear passenger window. |
| ScheduledChargingMode | Charging | ScheduledChargingModeValue enum | charge\_state.scheduled\_charging\_mode | The mode for scheduled charging. |
| ScheduledChargingPending | Charging | boolean | charge\_state.scheduled\_charging\_pending | If a charge session is scheduled. |
| ScheduledChargingStartTime | Charging | timestamp | charge\_state.scheduled\_charging\_start\_time | The time charging is scheduled to begin. |
| SeatHeaterLeft | Climate | integer | climate\_state.seat\_heater\_left | The level of the front left seat heater. Values range from 0 (off) to 3 (high). |
| SeatHeaterRearCenter | Climate | integer | climate\_state.seat\_heater\_rear\_center | The level of the rear center seat heater. Values range from 0 (off) to 3 (high). |
| SeatHeaterRearLeft | Climate | integer | climate\_state.seat\_heater\_rear\_left | The level of the rear left seat heater. Values range from 0 (off) to 3 (high). |
| SeatHeaterRearRight | Climate | integer | climate\_state.seat\_heater\_rear\_right | The level of the rear right seat heater. Values range from 0 (off) to 3 (high). |
| SeatHeaterRight | Climate | integer | climate\_state.seat\_heater\_right | The level of the right seat heater. Values range from 0 (off) to 3 (high). |
| SentryMode | Vehicle State | SentryModeState enum | vehicle\_state.sentry\_mode | The current state of sentry mode. |
| ServiceMode | Vehicle State | boolean | vehicle\_state.service\_mode | If service mode is enabled. |
| Setting24HourTime | User Preference | boolean | gui\_settings.gui\_24\_hour\_time | If 24 hour time is preferred for displaying time. |
| SettingChargeUnit | User Preference | ChargeUnitPreference enum | gui\_settings.gui\_charge\_rate\_units | The preferred unit for displaying charge range. |
| SettingDistanceUnit | User Preference | DistanceUnit enum | gui\_settings.gui\_distance\_units | The units the vehicle uses when displaying distance. |
| SettingTemperatureUnit | User Preference | TemperatureUnit enum | gui\_settings.gui\_temperature\_units | The preferred unit for displaying temperature data. |
| SettingTirePressureUnit | User Preference | PressureUnit enum | gui\_settings.gui\_tirepressure\_units | The preferred unit for displaying pressure data. |
| Soc | Charging | real | charge\_state.usable\_battery\_level | The usable state of charge of the vehicle. |
| SoftwareUpdateDownloadPercentComplete | Vehicle State | integer | vehicle\_state.software\_update.download\_perc | The percent of the software update that has been downloaded. |
| SoftwareUpdateExpectedDurationMinutes | Vehicle State | integer | vehicle\_state.software\_update.expected\_duration\_sec | The number of minutes a software update is estimated to take. |
| SoftwareUpdateInstallationPercentComplete | Vehicle State | integer | vehicle\_state.software\_update.install\_perc | The percent a software update has finished installing. |
| SoftwareUpdateScheduledStartTime | Vehicle State | long | vehicle\_state.software\_update.scheduled\_time\_ms | The time a software update is scheduled to begin installing. |
| SoftwareUpdateVersion | Vehicle State | string | vehicle\_state.software\_update.version | The version of an available software update. |
| SpeedLimitMode | Vehicle State | boolean | vehicle\_state.speed\_limit\_mode.active | If speed limit mode is enabled. |
| SunroofInstalled | Vehicle Configuration | SunroofInstalledState enum | vehicle\_config.sun\_roof\_installed | The installation state of a sunroof. |
| SuperchargerSessionTripPlanner | Charging | boolean | charge\_state.supercharger\_session\_trip\_planner | If the current supercharging session is part of a trip plan. |
| TimeToFullCharge | Charging | real | charge\_state.minutes\_to\_full\_charge, charge\_state.time\_to\_full\_charge | The number of hours until charging is complete. |
| TpmsHardWarnings | Service | TireLocation enum | vehicle\_state.tpms\_hard\_warning\_fl, vehicle\_state.tpms\_hard\_warning\_fr, vehicle\_state.tpms\_hard\_warning\_rl, vehicle\_state.tpms\_hard\_warning\_rr | Indicates a tire's pressure needs to be inspected and is severely out of nominal range. |
| TpmsLastSeenPressureTimeFl | Service | timestamp | vehicle\_state.tpms\_last\_seen\_pressure\_time\_fl | The time the front left tire's pressure was last measured. |
| TpmsLastSeenPressureTimeFr | Service | timestamp | vehicle\_state.tpms\_last\_seen\_pressure\_time\_fr | The time the front right tire's pressure was last measured. |
| TpmsLastSeenPressureTimeRl | Service | timestamp | vehicle\_state.tpms\_last\_seen\_pressure\_time\_rl | The time the rear left tire's pressure was last measured. |
| TpmsLastSeenPressureTimeRr | Service | timestamp | vehicle\_state.tpms\_last\_seen\_pressure\_time\_rr | The time the rear right tire's pressure was last measured. |
| TpmsPressureFl | Service | real | vehicle\_state.tpms\_pressure\_fl | The last measured tire pressure of the front left tire in bar. |
| TpmsPressureFr | Service | real | vehicle\_state.tpms\_pressure\_fr | The last measured tire pressure of the front right tire in bar. |
| TpmsPressureRl | Service | real | vehicle\_state.tpms\_pressure\_rl | The last measured tire pressure of the rear left tire in bar. |
| TpmsPressureRr | Service | real | vehicle\_state.tpms\_pressure\_fr | The last measured tire pressure of the rear right tire in bar. |
| TpmsSoftWarnings | Service | TireLocation enum | vehicle\_state.tpms\_soft\_warning\_fl, vehicle\_state.tpms\_soft\_warning\_fr, vehicle\_state.tpms\_soft\_warning\_rl, vehicle\_state.tpms\_soft\_warning\_rr | Indicates a tire's pressure needs to be inspected and is slightly out of nominal range. |
| Trim | Vehicle Configuration | string | vehicle\_config.trim\_badging | The trim of the vehicle. |
| ValetModeEnabled | Vehicle State | boolean | vehicle\_state.valet\_mode | If valet mode is enabled. |
| VehicleName | Vehicle Configuration | string | vehicle\_state.vehicle\_name | The nickname of the vehicle. |
| VehicleSpeed | Driving | real | drive\_state.speed | The speed of the vehicle is miles per hour. |
| Version | Vehicle Configuration | string | vehicle\_state.car\_version | The current firmware version of the vehicle. |
| WheelType | Vehicle Configuration | string | vehicle\_config.wheel\_type | The type of wheel installed on the vehicle. |
| WiperHeatEnabled | Climate | boolean | climate\_state.wiper\_blade\_heater | If the wiper heater are turned on. |

### Vehicle Alerts

Alerts provide information about potential issues with a vehicle. Up-to-date Alert definitions are available [here](https://fleet-api-files-prd.tesla.com/alert_dictionary.csv).

---

## Source

- [Fleet Telemetry](https://developer.tesla.com/docs/fleet-api/fleet-telemetry)
- [Available Data](https://developer.tesla.com/docs/fleet-api/fleet-telemetry/available-data)
