# <img src="https://images.mindcloud.co/apps/icons/idiizt-btz-o-logos_1774368524483.jpeg" alt="Zakeke logo" width="28" height="28"> Zakeke: Universal API

Visual commerce platform for product customization, 3D configuration, orders, designs, and compositions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zakeke/latest
- **Category:** Commerce
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zakeke.com/
- **Vendor API docs:** https://docs.zakeke.com/docs/API/Introduction-API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Seller Setup Status](actions/retrieve-seller-setup-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/retrieve-seller-setup-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Count Designs](actions/count-designs.md) | read |  |
| [Duplicate Design](actions/duplicate-design.md) | create |  |
| [Retrieve Design By ID](actions/retrieve-design-by-id.md) | read |  |
| [Retrieve Design Items](actions/retrieve-design-items.md) | read |  |
| [Retrieve Print-Ready File](actions/retrieve-print-ready-file.md) | read |  |
| [Retrieve Print-Ready ZIP](actions/retrieve-print-ready-zip.md) | read |  |

### Carts

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Composition Cart Info](actions/retrieve-composition-cart-info.md) | read |  |

### Csv Import Result

| Action | Operation | Description |
| --- | --- | --- |
| [Check Import Status](actions/check-import-status.md) | read |  |

### Csv Import Task

| Action | Operation | Description |
| --- | --- | --- |
| [Import Products Via CSV](actions/import-products-via-csv.md) | create |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Register Order](actions/register-order.md) | create |  |
| [Retrieve Order By Code](actions/retrieve-order-by-code.md) | read |  |
| [Retrieve Order By ID](actions/retrieve-order-by-id.md) | read |  |

### Provider Product

| Action | Operation | Description |
| --- | --- | --- |
| [Import Provider Products](actions/import-provider-products.md) | create |  |
| [Update Provider Products](actions/update-provider-products.md) | update |  |

### Provider Product Template

| Action | Operation | Description |
| --- | --- | --- |
| [Import Provider Product Templates](actions/import-provider-product-templates.md) | create |  |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Seller Setup Status](actions/retrieve-seller-setup-status.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Templates By Code](actions/delete-templates-by-code.md) | delete |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Composition By ID](actions/retrieve-composition-by-id.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers Who Created Compositions](actions/list-customers-who-created-compositions.md) | read |  |
| [List Customers Who Created Designs](actions/list-customers-who-created-designs.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Register Webhook](actions/register-webhook.md) | create |  |

