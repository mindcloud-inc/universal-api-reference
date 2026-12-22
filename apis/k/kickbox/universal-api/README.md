# <img src="https://images.mindcloud.co/apps/icons/kickbox_1773861998537.png" alt="Kickbox logo" width="28" height="28"> Kickbox: Universal API

Verify individual emails and batch email lists with Kickbox.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kickbox/latest
- **Category:** Marketing
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kickbox.com
- **Vendor API docs:** https://docs.kickbox.com/docs/api-overview-copy

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Email](actions/verify-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kickbox/actions/verify-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (3)

### Batch Verification Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch Verification Status](actions/get-batch-verification-status.md) | read | Retrieves a batch verification job from Kickbox. |
| [Start Batch Verification](actions/start-batch-verification.md) | create | Starts a batch email verification job in Kickbox. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Verifies an email address with Kickbox. |

