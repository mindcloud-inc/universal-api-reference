# <img src="https://images.mindcloud.co/apps/icons/t-pscheck_1776945993833.png" alt="TPSCheck logo" width="28" height="28"> TPSCheck: Universal API

Check TPS/CTPS status, validate phone numbers, and track credits

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tPSCheck/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tpscheck.uk/
- **Vendor API docs:** https://www.tpscheck.uk/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tPSCheck/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get credits](actions/get-credits.md) | read |  |

### Phonecheckresult

| Action | Operation | Description |
| --- | --- | --- |
| [Batch check phone numbers](actions/batch-check-phone-numbers.md) | read |  |
| [Check phone number](actions/check-phone-number.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check status](actions/check-status.md) | read |  |

