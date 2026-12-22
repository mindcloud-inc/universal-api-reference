# <img src="https://images.mindcloud.co/apps/icons/mailsso_1774393803460.png" alt="mails.so logo" width="28" height="28"> mails.so: Universal API

Validate email addresses and retrieve async bulk validation results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailsso/latest
- **Category:** Communication / Email Communications
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mails.so
- **Vendor API docs:** https://docs.mails.so/intro/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Email](actions/validate-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailsso/actions/validate-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "user@example.com"
  }
}'
```

## Actions (3)

### Batch Validation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch Validation Job](actions/create-batch-validation-job.md) | create | Creates a new batch validation job in mails.so. |
| [Retrieve Batch Validation Job](actions/retrieve-batch-validation-job.md) | read | Retrieves a batch validation job from mails.so. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Retrieves email validation results from mails.so. |

