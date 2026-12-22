# <img src="https://images.mindcloud.co/apps/icons/c-drplatform_1776171606519.png" alt="CDR Platform logo" width="28" height="28"> CDR Platform: Universal API

Price, purchase, and verify carbon removal orders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cDRPlatform/latest
- **Category:** Commerce / Procurement
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cdrplatform.com
- **Vendor API docs:** https://cdrplatform.com/docs/open-api-schema

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Calculate CO2 Removal Price](actions/calculate-co2-removal-price.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cDRPlatform/actions/calculate-co2-removal-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "weightUnit": "kg",
    "currency": "usd",
    "items[].methodType": "forestation",
    "items[].cdrAmount": "1000"
  }
}'
```

## Actions (3)

### Cdr Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Get CDR Certificate By ID](actions/get-cdr-certificate-by-id.md) | read | Retrieves a CDR certificate by ID from CDR Platform. |

### Co2 Removal Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate CO2 Removal Price](actions/calculate-co2-removal-price.md) | read | Calculates CO2 removal pricing in CDR Platform. |

### Co2 Removal Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Purchase CO2 Removal](actions/purchase-co2-removal.md) | create | Creates a CO2 removal purchase in CDR Platform. |

