# <img src="https://images.mindcloud.co/apps/icons/e-protect_1794232846835.png" alt="3E Protect logo" width="28" height="28"> 3E Protect: Universal API

Manage chemical inventory, locations, and Safety Data Sheets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eProtect/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.3eco.com/3e-solutions/chemical-workplace-safety/3e-protect/
- **Vendor API docs:** https://secure.3eonline.com/webservices/AccountServicesV2Api/swagger/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Locations](actions/list-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eProtect/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Catalog Item

| Action | Operation | Description |
| --- | --- | --- |
| [Add Catalog Item Identifiers](actions/add-catalog-item-identifiers.md) | update |  |
| [Create Catalog Item](actions/create-catalog-item.md) | create |  |
| [Create Catalog Item with SDS Attachment](actions/create-catalog-item-with-sds-attachment.md) | create |  |
| [Deactivate Catalog Item](actions/deactivate-catalog-item.md) | delete |  |
| [Get Catalog Item](actions/get-catalog-item.md) | read |  |
| [Get Catalog Item by GUID](actions/get-catalog-item-by-guid.md) | read |  |
| [Get Catalog Item by Language and Country](actions/get-catalog-item-by-language-and-country.md) | read |  |
| [Link Catalog Item Identifier](actions/link-catalog-item-identifier.md) | update |  |
| [List Deactivated Catalog Items](actions/list-deactivated-catalog-items.md) | read |  |
| [List Unlinked Catalog Items](actions/list-unlinked-catalog-items.md) | read |  |
| [Search Catalog Items](actions/search-catalog-items.md) | read |  |
| [Set Catalog Item Custom Values](actions/set-catalog-item-custom-values.md) | update |  |
| [Update Catalog Item](actions/update-catalog-item.md) | update |  |

### Catalog Page

| Action | Operation | Description |
| --- | --- | --- |
| [Search Catalog Items Page](actions/search-catalog-items-page.md) | read |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Value Names](actions/list-custom-value-names.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a file from the https://3eonline.com/ImageServer/ImageViewer.aspx URL |

### Inventory Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Catalog Item to Location](actions/assign-catalog-item-to-location.md) | update |  |
| [Assign Catalog Item to Location by GUID](actions/assign-catalog-item-to-location-by-guid.md) | update |  |
| [Create Catalog Item in Locations](actions/create-catalog-item-in-locations.md) | create |  |
| [Create Catalog Item in Locations with SDS Attachment](actions/create-catalog-item-in-locations-with-sds-attachment.md) | create |  |
| [Remove Catalog Item from Location](actions/remove-catalog-item-from-location.md) | delete |  |
| [Remove Catalog Item from Location by GUID](actions/remove-catalog-item-from-location-by-guid.md) | delete |  |
| [Remove Catalog Item from Locations](actions/remove-catalog-item-from-locations.md) | delete |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create |  |
| [Delete Location](actions/delete-location.md) | delete |  |
| [Get Location by GUID](actions/get-location-by-guid.md) | read |  |
| [Get Location by ID](actions/get-location-by-id.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |
| [Update Location](actions/update-location.md) | update |  |

### Product Identifier Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Identifier Sources](actions/list-product-identifier-sources.md) | read |  |

### Sds Obtainment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel SDS Obtainment](actions/cancel-sds-obtainment.md) | update |  |
| [List SDS Obtainment Status Changes](actions/list-sds-obtainment-status-changes.md) | read |  |
| [List SDS Obtainment Status Notes](actions/list-sds-obtainment-status-notes.md) | read |  |
| [Respond to SDS Customer Action](actions/respond-to-sds-customer-action.md) | update |  |

### Sds Requirement

| Action | Operation | Description |
| --- | --- | --- |
| [Add Location SDS Requirement](actions/add-location-sds-requirement.md) | create |  |
| [Get Location SDS Requirements](actions/get-location-sds-requirements.md) | read |  |
| [List SDS Requirements](actions/list-sds-requirements.md) | read |  |

### Sds Revision

| Action | Operation | Description |
| --- | --- | --- |
| [Upload SDS Revision](actions/upload-sds-revision.md) | create |  |

