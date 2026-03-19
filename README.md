# Tesla Fleet API Skills

A collection of [Skills](https://github.com/vercel/skills) for the [Tesla Fleet API](https://developer.tesla.com/docs/fleet-api). These skills provide comprehensive API documentation that AI coding assistants can use to help you build integrations with Tesla vehicles and energy products.

## Skills

| Skill | Description |
| --- | --- |
| `tesla-fleet-api-overview` | Getting started with Fleet API, conventions, request/response formats, status codes, regional base URLs, best practices, and legal requirements. |
| `tesla-fleet-api-auth` | All authentication flows: partner tokens, third-party tokens, third-party business tokens, OAuth scopes, and refresh token management. |
| `tesla-fleet-api-vehicles` | Vehicle data endpoints (list, get, wake, fleet status, telemetry config) and vehicle commands (lock/unlock, climate, charging, trunk, etc.). |
| `tesla-fleet-api-energy` | Energy product endpoints for Powerwall and Solar: live status, site info, backup history, energy history, grid import/export, storm mode, and time-of-use settings. |
| `tesla-fleet-api-charging` | Charging history, charging invoices, and business fleet charging session data. |
| `tesla-fleet-api-users` | User endpoints: account info, feature config, orders, and region detection. |
| `tesla-fleet-api-partners` | Partner endpoints: account registration, public key retrieval, and fleet telemetry error diagnostics. |
| `tesla-fleet-api-virtual-keys` | Virtual key setup and management: key pair generation, public key hosting, vehicle pairing deep links, and access revocation. |
| `tesla-fleet-api-telemetry` | Fleet Telemetry server setup, vehicle configuration, system behavior, all available data fields with types and descriptions, and pricing analysis. |
| `tesla-fleet-api-billing` | Billing model, rate limits, billing limits, payment configuration, and cost optimization strategies with case studies. |

## Installation

```bash
npx skills add david-pivonka/tesla-fleet-api-skills
```

Or install individual skills:

```bash
npx skills add david-pivonka/tesla-fleet-api-skills/tesla-fleet-api-auth
npx skills add david-pivonka/tesla-fleet-api-skills/tesla-fleet-api-vehicles
npx skills add david-pivonka/tesla-fleet-api-skills/tesla-fleet-api-telemetry
```

## Links

- [Tesla Fleet API Documentation](https://developer.tesla.com/docs/fleet-api)
- [Tesla Developer Portal](https://developer.tesla.com)
- [Tesla Vehicle Command SDK](https://github.com/teslamotors/vehicle-command)
- [Tesla Fleet Telemetry Server](https://github.com/teslamotors/fleet-telemetry)

## License

This project contains documentation derived from the [Tesla Fleet API](https://developer.tesla.com/docs/fleet-api). All Tesla trademarks and API documentation are property of Tesla, Inc. This skills package is provided for developer convenience and is not affiliated with or endorsed by Tesla.
