---
name: tesla-fleet-api-charging
description: Use when working with Tesla charging history, charging invoices, or charging session data via the Fleet API. Covers endpoints for retrieving paginated charging history, downloading invoice PDFs, and accessing business fleet charging sessions.
---

# Tesla Fleet API Charging Endpoints

## Endpoints

### charging\_history

```
GET /api/1/dx/charging/history
```

Returns the paginated charging history.

### charging\_invoice

```
GET /api/1/dx/charging/invoice/{id}
```

Returns a charging invoice pdf for an event from [charging history](https://developer.tesla.com/docs/fleet-api/endpoints/charging-endpoints#charging-history).

### charging\_sessions (only for business fleet owners)

```
GET /api/1/dx/charging/sessions
```

Returns the charging session information including pricing and energy data. This endpoint is only available for business accounts that own a fleet of vehicles.

---

## Source

- [Charging Endpoints](https://developer.tesla.com/docs/fleet-api/endpoints/charging-endpoints)
