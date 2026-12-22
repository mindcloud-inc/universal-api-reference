# <img src="https://images.mindcloud.co/apps/icons/688202f83990f13bdb4e01a7-n2b-256x256_1775138794651.png" alt="no2bounce logo" width="28" height="28"> no2bounce: Universal API

Validate email lists with no2bounce bulk verification jobs and retrieve validation status results for deliverability workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/no2bounce/latest
- **Category:** Marketing
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.no2bounce.com
- **Vendor API docs:** https://www.no2bounce.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Bulk Validation Status](actions/get-bulk-validation-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/no2bounce/actions/get-bulk-validation-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingId": "Paste the tracking ID"
  }
}'
```

## Actions (2)

### Validation Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Validation Status](actions/get-bulk-validation-status.md) | read | Retrieves bulk validation status from no2bounce by tracking ID. |
| [Submit Bulk Validation](actions/submit-bulk-validation.md) | create | Creates a bulk validation job in no2bounce. |

