# <img src="https://images.mindcloud.co/apps/icons/emailable_1774029572462.png" alt="Emailable logo" width="28" height="28"> Emailable: Universal API

Email verification platform for validating individual and batch email addresses and checking account credit availability.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailable/latest
- **Category:** Communication / Email Communications
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://emailable.com
- **Vendor API docs:** https://emailable.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailable/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account information from Emailable. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Verifies an email address in Emailable. |

### Verification Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Verification Batch](actions/create-verification-batch.md) | create | Creates an email verification batch in Emailable. |
| [Get Batch Status](actions/get-batch-status.md) | read | Retrieves the status of a batch from Emailable. |

