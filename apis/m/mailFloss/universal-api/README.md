# <img src="https://images.mindcloud.co/apps/icons/224067_1775159079116.png" alt="MailFloss logo" width="28" height="28"> MailFloss: Universal API

Verify emails, manage deletion requests, and update integration settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailFloss/latest
- **Category:** Communication / Email Communications
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailfloss.com
- **Vendor API docs:** https://developers.mailfloss.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Email Address](actions/verify-email-address.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/verify-email-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (7)

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Emails](actions/delete-emails.md) | delete | Deletes email addresses from MailFloss privacy storage. |
| [Get Batch Verification Results](actions/get-batch-verification-results.md) | read | Retrieves batch email verification results from MailFloss. |
| [Verify Email Address](actions/verify-email-address.md) | read | Verifies an email address with MailFloss. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Change Integration Setting](actions/change-integration-setting.md) | update | Updates an integration setting in MailFloss. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch Verification Job](actions/cancel-batch-verification-job.md) | update | Cancels a batch email verification job in MailFloss. |
| [Create Batch Verification Job](actions/create-batch-verification-job.md) | create | Creates a batch email verification job in MailFloss. |
| [Get Batch Verification Status](actions/get-batch-verification-status.md) | read | Retrieves batch email verification job status from MailFloss. |

