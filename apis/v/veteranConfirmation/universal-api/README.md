# <img src="https://images.mindcloud.co/apps/icons/veteran-confirmation_1777927053668.png" alt="Veteran Confirmation logo" width="28" height="28"> Veteran Confirmation: Universal API

Confirm Title 38 Veteran status with VA

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/veteranConfirmation/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.va.gov/explore/api/veteran-confirmation
- **Vendor API docs:** https://developer.va.gov/explore/api/veteran-confirmation/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Confirm Veteran Status](actions/confirm-veteran-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veteranConfirmation/actions/confirm-veteran-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "Alfredo",
    "lastName": "Armstrong",
    "birthDate": "1993-06-08",
    "streetAddressLine1": "17020 Tortoise St",
    "city": "Round Rock",
    "state": "TX",
    "zipCode": "78664",
    "country": "USA"
  }
}'
```

## Actions (1)

### Veteran Status Confirmation

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Veteran Status](actions/confirm-veteran-status.md) | read |  |

