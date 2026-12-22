# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-26-at-18_1774560515664.png" alt="Surplus Lines Tax logo" width="28" height="28"> Surplus Lines Tax: Universal API

REST API for surplus lines tax calculations across all 50 U.S. states, DC, Puerto Rico, and the U.S. Virgin Islands, including stamping fees, regulatory charges, and historical rate lookups for insurance workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/surplusLinesTax/latest
- **Category:** Commerce / Accounting
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://surpluslinesapi.com
- **Vendor API docs:** https://surpluslinesapi.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Historical Surplus Lines Tax Rates](actions/retrieve-historical-surplus-lines-tax-rates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surplusLinesTax/actions/retrieve-historical-surplus-lines-tax-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "state": "string"
  }
}'
```

## Actions (2)

### Historical Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Historical Surplus Lines Tax Rates](actions/retrieve-historical-surplus-lines-tax-rates.md) | read |  |

### Tax Calculation

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Surplus Lines Taxes](actions/calculate-surplus-lines-taxes.md) | create |  |

