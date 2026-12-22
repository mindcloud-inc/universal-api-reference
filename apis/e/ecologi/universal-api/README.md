# <img src="https://images.mindcloud.co/apps/icons/ecologi_1773868619948.png" alt="Ecologi logo" width="28" height="28"> Ecologi: Universal API

Fund climate action and report environmental impact

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ecologi/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ecologi.com
- **Vendor API docs:** https://docs.ecologi.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Total Number of Trees](actions/get-total-number-of-trees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ecologi/actions/get-total-number-of-trees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "business-name"
  }
}'
```

## Actions (9)

### Carbon Avoidance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Total Tonnes of CO2e Avoided](actions/get-total-tonnes-of-co2e-avoided.md) | read | Retrieves total CO2e avoided from Ecologi. |
| [Purchase Carbon Avoidance](actions/purchase-carbon-avoidance.md) | create | Purchases carbon avoidance through Ecologi. |

### Carbon Removal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Total Tonnes of CO2e Removed](actions/get-total-tonnes-of-co2e-removed.md) | read | Retrieves total CO2e removed from Ecologi. |
| [Purchase Carbon Removals](actions/purchase-carbon-removals.md) | create | Purchases carbon removals through Ecologi. |

### Habitat Restoration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Total Habitat Restored](actions/get-total-habitat-restored.md) | read | Retrieves total habitat restored from Ecologi. |
| [Purchase Habitat Restoration](actions/purchase-habitat-restoration.md) | create | Purchases habitat restoration through Ecologi. |

### Impact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Total Impact](actions/get-total-impact.md) | read | Retrieves total impact from Ecologi. |

### Trees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Total Number of Trees](actions/get-total-number-of-trees.md) | read | Retrieves total trees planted from Ecologi. |
| [Purchase Trees](actions/purchase-trees.md) | create | Purchases trees through Ecologi. |

