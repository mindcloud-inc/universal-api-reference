# <img src="https://images.mindcloud.co/apps/icons/caller-api_1774987447992.png" alt="CallerAPI logo" width="28" height="28"> CallerAPI: Universal API

Look up phone reputation, porting, identity, and spam reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/callerAPI/latest
- **Category:** Support / Contact Center
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://callerapi.com
- **Vendor API docs:** https://docs.callerapi.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance and Email](actions/get-balance-and-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callerAPI/actions/get-balance-and-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance and Email](actions/get-balance-and-email.md) | read | Retrieves account balance and email from CallerAPI. |

### Phone Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Spam Score and HLR](actions/lookup-spam-score-and-hlr.md) | read | Retrieves spam score and HLR data from CallerAPI. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscriptions from CallerAPI. |

