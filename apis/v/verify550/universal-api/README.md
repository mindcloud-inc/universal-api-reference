# <img src="https://images.mindcloud.co/apps/icons/verify550_1774906451994.png" alt="Verify550 logo" width="28" height="28"> Verify550: Universal API

Verify emails, validate lists, and export verification results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/verify550/latest
- **Category:** Communication / Email Communications
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://verify550.com
- **Vendor API docs:** https://verify550.com/documentation/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Single Email](actions/verify-single-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verify550/actions/verify-single-email/run" \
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

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Single Email](actions/verify-single-email.md) | read | Verifies a single email address with Verify550. |

### Export Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Download Verification Results](actions/download-verification-results.md) | read | Downloads verification result files from Verify550. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Processed File](actions/download-processed-file.md) | read | Downloads a processed file from Verify550. |
| [Download Ready File](actions/download-ready-file.md) | read | Downloads a ready verification file from Verify550. |
| [Upload Bulk Email File](actions/upload-bulk-email-file.md) | create | Uploads a bulk email file to Verify550. |
| [Upload Bulk Phone File](actions/upload-bulk-phone-file.md) | create | Uploads a bulk phone file to Verify550. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Verification Job](actions/get-verification-job.md) | read | Retrieves a verification job from Verify550. |

