# <img src="https://images.mindcloud.co/apps/icons/fleetio_1782742767607.png" alt="Fleetio logo" width="28" height="28"> Fleetio: Universal API

Fleetio fleet management API for vehicles, maintenance, fuel, meter tracking, vendors, and contacts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fleetio/latest
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fleetio.com/
- **Vendor API docs:** https://developer.fleetio.com/docs/api/fleetio-developer-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Vehicles](actions/list-vehicles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/list-vehicles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (38)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Fleetio. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Fleetio. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Fleetio. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a specific contact from Fleetio. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Fleetio. |

### Fuel Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fuel Entry](actions/create-fuel-entry.md) | create | Creates a new fuel entry in Fleetio. |
| [Delete Fuel Entry](actions/delete-fuel-entry.md) | delete | Deletes an existing fuel entry from Fleetio. |
| [List Fuel Entries](actions/list-fuel-entries.md) | read | Retrieves a list of fuel entries from Fleetio. |
| [Retrieve Fuel Entry](actions/retrieve-fuel-entry.md) | read | Retrieves a specific fuel entry from Fleetio. |
| [Update Fuel Entry](actions/update-fuel-entry.md) | update | Updates an existing fuel entry in Fleetio. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Fleetio. |
| [Delete Issue](actions/delete-issue.md) | delete | Deletes an existing issue from Fleetio. |
| [List Issues](actions/list-issues.md) | read | Retrieves a list of issues from Fleetio. |
| [Retrieve Issue](actions/retrieve-issue.md) | read | Retrieves a specific issue from Fleetio. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Fleetio. |

### Meter Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meter Entry](actions/create-meter-entry.md) | create | Creates a new meter entry in Fleetio. |
| [Delete Meter Entry](actions/delete-meter-entry.md) | delete | Deletes an existing meter entry from Fleetio. |
| [List Meter Entries](actions/list-meter-entries.md) | read | Retrieves a list of meter entries from Fleetio. |
| [Retrieve Meter Entry](actions/retrieve-meter-entry.md) | read | Retrieves a specific meter entry from Fleetio. |

### Service Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Entry](actions/create-service-entry.md) | create | Creates a new service entry in Fleetio. |
| [List Service Entries](actions/list-service-entries.md) | read | Retrieves a list of service entries from Fleetio. |
| [Retrieve Service Entry](actions/retrieve-service-entry.md) | read | Retrieves a specific service entry from Fleetio. |
| [Update Service Entry](actions/update-service-entry.md) | update | Updates an existing service entry in Fleetio. |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vehicle](actions/create-vehicle.md) | create | Creates a new vehicle in Fleetio. |
| [Delete Vehicle](actions/delete-vehicle.md) | delete | Deletes an existing vehicle from Fleetio. |
| [List Vehicles](actions/list-vehicles.md) | read | Retrieves a list of vehicles from Fleetio. |
| [Retrieve Vehicle](actions/retrieve-vehicle.md) | read | Retrieves a specific vehicle from Fleetio. |
| [Update Vehicle](actions/update-vehicle.md) | update | Updates an existing vehicle in Fleetio. |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create | Creates a new vendor in Fleetio. |
| [Delete Vendor](actions/delete-vendor.md) | delete | Deletes an existing vendor from Fleetio. |
| [List Vendors](actions/list-vendors.md) | read | Retrieves a list of vendors from Fleetio. |
| [Retrieve Vendor](actions/retrieve-vendor.md) | read | Retrieves a specific vendor from Fleetio. |
| [Update Vendor](actions/update-vendor.md) | update | Updates an existing vendor in Fleetio. |

### Work Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Work Order](actions/create-work-order.md) | create | Creates a new work order in Fleetio. |
| [Delete Work Order](actions/delete-work-order.md) | delete | Deletes an existing work order from Fleetio. |
| [List Work Orders](actions/list-work-orders.md) | read | Retrieves a list of work orders from Fleetio. |
| [Retrieve Work Order](actions/retrieve-work-order.md) | read | Retrieves a specific work order from Fleetio. |
| [Update Work Order](actions/update-work-order.md) | update | Updates an existing work order in Fleetio. |

