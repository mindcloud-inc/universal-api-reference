# <img src="https://images.mindcloud.co/apps/icons/jetbuilt-icon_1782393779179.png" alt="Jetbuilt logo" width="28" height="28"> Jetbuilt: Universal API

Jetbuilt through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jetbuilt/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://jetbuilt.com/
- **Vendor API docs:** https://api.jetbuilt.com/customers#introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project Items](actions/get-project-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-project-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

## Actions (42)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Update Client Contact](actions/update-client-contact.md) | update | Update a specified contact for a specified client. |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Stock Products](actions/get-all-stock-products.md) | read | Retrieves all of your stock products. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Stock Items](actions/get-all-stock-items.md) | read | Retrieves all of your stock items. |
| [Get Project Items](actions/get-project-items.md) | read |  |
| [Get Project Service Packages](actions/get-project-service-packages.md) | read | Retrieve all of the service_packages attached to a given project. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Product](actions/create-a-product.md) | create |  |
| [Create a Project Revision](actions/create-a-project-revision.md) | create |  |
| [Create Client](actions/create-client.md) | create |  |
| [Create Client Contact](actions/create-client-contact.md) | create |  |
| [Create Project](actions/create-project.md) | create |  |
| [Create Project Item](actions/create-project-item.md) | create |  |
| [Create Project System](actions/create-project-system.md) | read |  |
| [Get a Product](actions/get-a-product.md) | read |  |
| [Get All Products](actions/get-all-products.md) | read |  |
| [Get Client](actions/get-client.md) | read | Get a Client |
| [Get Client Contacts](actions/get-client-contacts.md) | read |  |
| [Get All Clients](actions/get-clients.md) | read | Get a Clients |
| [Get Company](actions/get-company.md) | read |  |
| [Get Market Segment](actions/get-market-segment.md) | read |  |
| [Get Project Factors](actions/get-project-factors.md) | read |  |
| [Get Project Systems](actions/get-project-systems.md) | read |  |
| [Get Proposals](actions/get-proposals.md) | read |  |
| [Get Sources](actions/get-sources.md) | read |  |
| [Get Tags](actions/get-tags.md) | read | Retrieves the tags for a specific project. |
| [Get Users](actions/get-users.md) | read |  |
| [Update a Project Item](actions/update-a-project-item.md) | update |  |
| [Update Client](actions/update-client.md) | update |  |
| [Update Project](actions/update-project.md) | update |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get a product for a vendor](actions/get-a-product-for-a-vendor.md) | read | This endpoint retrieves a product for a vendor by ID. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Room](actions/get-a-room.md) | read | Retrieve the details of an individual project room. Equipment and labor totals (cost & price). Line items in this room. Project factors,… |
| [Get All Rooms](actions/get-all-rooms.md) | read |  |
| [Get Project Options](actions/get-project-options.md) | read |  |
| [Get Projects](actions/get-projects.md) | read |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Purchasing](actions/get-project-purchasing.md) | read |  |
| [Get Purchase Order](actions/get-purchase-order.md) | read |  |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Case](actions/get-service-case.md) | read |  |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Labor Presets](actions/get-labor-presets.md) | read | Retrieves all labor presets for your company. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Get an User by id |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Vendor](actions/get-a-vendor.md) | read | This endpoint retrieves a vendor by ID. |
| [Get All Products for a Vendor](actions/get-all-products-for-a-vendor.md) | read | Retrieves all products with your connected pricing for a specified vendor. |
| [List Vendors](actions/get-all-vendors.md) | read |  |
| [Get Purchasing Sources](actions/get-purchasing-sources.md) | read |  |

