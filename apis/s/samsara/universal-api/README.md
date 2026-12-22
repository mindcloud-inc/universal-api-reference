# <img src="https://files.readme.io/e946b5a-favicon.ico" alt="Samsara logo" width="28" height="28"> Samsara: Universal API

Connect Samsara fleet, driver, vehicle, asset, routing, safety, and compliance data to MindCloud workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/samsara/latest
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.samsara.com/
- **Vendor API docs:** https://developers.samsara.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization](actions/get-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/samsara/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address](actions/get-address.md) | read |  |
| [List Addresses](actions/list-addresses.md) | read |  |

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Assets](actions/list-assets.md) | read |  |

### Driver

| Action | Operation | Description |
| --- | --- | --- |
| [Get Driver](actions/get-driver.md) | read |  |
| [List Drivers](actions/list-all-drivers.md) | read |  |

### Driver-vehicle Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [List Driver-Vehicle Assignments](actions/list-driver-vehicle-assignments.md) | read |  |

### Dvir

| Action | Operation | Description |
| --- | --- | --- |
| [Stream DVIRs](actions/stream-dvirs.md) | read |  |

### Dvir Defect

| Action | Operation | Description |
| --- | --- | --- |
| [Stream DVIR Defects](actions/stream-dvir-defects.md) | read |  |

### Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Equipment](actions/get-equipment.md) | read |  |
| [List Equipment](actions/list-equipment.md) | read |  |

### Hos Clock

| Action | Operation | Description |
| --- | --- | --- |
| [Get HOS Clocks](actions/get-hos-clocks.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Driver](actions/create-driver.md) | create |  |
| [Update Driver](actions/update-driver.md) | update |  |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [List Routes](actions/list-routes.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read |  |
| [List Tags](actions/list-all-tags1.md) | read |  |

### Trailer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trailer](actions/get-trailer.md) | read |  |
| [List Trailers](actions/list-trailers.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### User Role

| Action | Operation | Description |
| --- | --- | --- |
| [List User Roles](actions/list-user-roles.md) | read |  |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vehicle](actions/get-vehicle.md) | read |  |
| [List Vehicles](actions/list-all-vehicles.md) | read |  |

### Vehicle Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vehicle Locations](actions/get-vehicle-locations.md) | read |  |

### Vehicle Stat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vehicle Stats](actions/get-vehicle-stats.md) | read |  |

