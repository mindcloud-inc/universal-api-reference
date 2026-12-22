# <img src="https://images.mindcloud.co/apps/icons/epicor-prophet21_1791908894393.png" alt="Epicor Prophet 21 logo" width="28" height="28"> Epicor Prophet 21: Universal API

Connect to Epicor Prophet 21 to read customers, contacts, addresses, sales orders, quotes, order lines, and product groups.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/epicorProphet21/latest
- **Category:** Commerce / ERP
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.epicor.com/en-us/industry-productivity-solutions/distribution/prophet-21/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Product Groups](actions/list-product-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-product-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [List Addresses](actions/list-addresses.md) | read |  |
| [List Entity Addresses](actions/list-entity-addresses.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Entity Contacts](actions/list-entity-contacts.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read |  |
| [List Entity Customers](actions/list-entity-customers.md) | read |  |

### Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Lines](actions/list-order-lines.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Orders](actions/list-sales-orders.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data View Metadata](actions/get-data-view-metadata.md) | read |  |
| [Get Data View Record](actions/get-data-view-record.md) | read |  |
| [Get Manifest Metadata](actions/get-manifest-metadata.md) | read |  |
| [Get OData Table Metadata](actions/get-odata-table-metadata.md) | read |  |
| [Get OData View Metadata](actions/get-odata-view-metadata.md) | read |  |
| [List Data Views](actions/list-data-views.md) | read |  |
| [List Manifest Collections](actions/list-manifest-collections.md) | read |  |
| [List OData Tables](actions/list-odata-tables.md) | read |  |
| [List OData Views](actions/list-odata-views.md) | read |  |
| [List Product Groups](actions/list-product-groups.md) | read |  |
| [Query Data View](actions/query-data-view.md) | read |  |
| [Query Manifest Collection](actions/query-manifest-collection.md) | read |  |
| [Query OData Table](actions/query-odata-table.md) | read |  |
| [Query OData Table with Body](actions/query-odata-table-with-body.md) | read |  |
| [Query OData View](actions/query-odata-view.md) | read |  |
| [Query OData View with Body](actions/query-odata-view-with-body.md) | read |  |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [List Quotes](actions/list-quotes.md) | read |  |

