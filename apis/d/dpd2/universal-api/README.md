# <img src="https://images.mindcloud.co/apps/icons/gedpdp_1776793983774.jpeg" alt="Dpd2 logo" width="28" height="28"> Dpd2: Universal API

Access your DPD account data, including storefronts, products, purchases, subscribers, and customers, with support for purchase reactivation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dpd2/latest
- **Category:** Commerce
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getdpd.com
- **Vendor API docs:** https://getdpd.com/docs/api/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping](actions/ping.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dpd2/actions/ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Retrieves API ping status from DPD. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from DPD by ID. |
| [List Products](actions/list-products.md) | read | Retrieves products from DPD, optionally filtered by storefront. |

### Storefront

| Action | Operation | Description |
| --- | --- | --- |
| [Get Storefront](actions/get-storefront.md) | read | Retrieves a storefront from DPD by ID. |
| [List Storefronts](actions/list-storefronts.md) | read | Retrieves storefronts from your DPD account. |

