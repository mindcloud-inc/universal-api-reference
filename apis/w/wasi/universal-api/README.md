# <img src="https://images.mindcloud.co/apps/icons/wasi_1774461885688.png" alt="Wasi logo" width="28" height="28"> Wasi: Universal API

Wasi is a real estate CRM and property management platform for brokers and agencies to manage properties, clients, and real estate operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wasi/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wasi.co
- **Vendor API docs:** https://api.wasi.co/docs/en/guide/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Properties](actions/list-properties.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### City

| Action | Operation | Description |
| --- | --- | --- |
| [List Cities With Property](actions/list-cities-with-property.md) | read | Retrieves cities with assigned properties from Wasi. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Wasi. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Wasi. |
| [List Clients](actions/list-clients.md) | read | Finds clients in Wasi by search criteria. |
| [List Property Clients](actions/list-property-clients.md) | read | Retrieves clients linked to a property in Wasi. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Wasi. |

### Client Property Link

| Action | Operation | Description |
| --- | --- | --- |
| [Link Client To Property](actions/link-client-to-property.md) | create | Creates a client-to-property relationship in Wasi. |
| [Remove Client Property Link](actions/remove-client-property-link.md) | delete | Deletes a client-to-property relationship from Wasi. |
| [Update Client Property Link](actions/update-client-property-link.md) | update | Updates a client-to-property relationship in Wasi. |

### Client Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Client Types](actions/list-client-types.md) | read | Retrieves client types from Wasi. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves countries from Wasi. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currencies from Wasi. |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Change Property Label](actions/change-property-label.md) | update | Updates a property label in Wasi. |
| [Create Property](actions/create-property.md) | create | Creates a new property in Wasi. |
| [Get Property](actions/get-property.md) | read | Retrieves a property from Wasi. |
| [Get Property Commission](actions/get-property-commission.md) | read | Retrieves a property's commission details from Wasi. |
| [List Client Properties](actions/list-client-properties.md) | read | Retrieves properties linked to a client in Wasi. |
| [List Properties](actions/list-properties.md) | read | Finds properties in Wasi by search criteria. |
| [Remove Property Label](actions/remove-property-label.md) | update | Removes a property label from Wasi. |
| [Send Property To Portals](actions/send-property-to-portals.md) | update | Updates a property's portal sync in Wasi. |
| [Update Property](actions/update-property.md) | update | Updates an existing property in Wasi. |

### Property Image

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Property Image](actions/remove-property-image.md) | delete | Deletes a property image from Wasi. |
| [Update Property Image](actions/update-property-image.md) | update | Updates a property image in Wasi. |
| [Upload Property Image](actions/upload-property-image.md) | create | Uploads a property image to Wasi. |

### Property Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Property Types](actions/list-property-types.md) | read | Retrieves property types from Wasi. |

