# <img src="https://images.mindcloud.co/apps/icons/simpliroute-icon_1777044551794.png" alt="SimpliRoute logo" width="28" height="28"> SimpliRoute: Universal API

Plan routes, optimize deliveries, manage visits, and track drivers and vehicles with SimpliRoute.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simpliRoute/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://simpliroute.com/
- **Vendor API docs:** https://documentation.simpliroute.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpliRoute/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves the authenticated account from SimpliRoute. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vehicle](actions/create-vehicle.md) | create | Creates a new vehicle in SimpliRoute. |
| [Delete Vehicle](actions/delete-vehicle.md) | delete | Deletes an existing vehicle from SimpliRoute. |
| [Update Vehicle](actions/update-vehicle.md) | update | Updates an existing vehicle in SimpliRoute. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a driver from SimpliRoute by ID. |
| [List Users](actions/list-users.md) | read | Retrieves drivers from SimpliRoute. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new driver in SimpliRoute. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing driver from SimpliRoute. |
| [Update User](actions/update-user.md) | update | Updates an existing driver in SimpliRoute. |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vehicle](actions/get-vehicle.md) | read | Retrieves a vehicle from SimpliRoute by ID. |
| [List Vehicles](actions/list-vehicles.md) | read | Retrieves vehicles from SimpliRoute. |

