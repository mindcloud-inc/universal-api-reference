# <img src="https://images.mindcloud.co/apps/icons/myemailverifier-client-apple-touch-icon_1775852873856.png" alt="MyEmailVerifier logo" width="28" height="28"> MyEmailVerifier: Universal API

Verify single email addresses, check remaining credits, and manage bulk verification jobs with MyEmailVerifier.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/myEmailVerifier/latest
- **Category:** Marketing
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://myemailverifier.com
- **Vendor API docs:** https://myemailverifier.com/real-time-email-verification

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Bulk Verification Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Verification File Info](actions/get-verification-file-info.md) | read | Retrieves bulk verification job details from MyEmailVerifier. |

### Bulk Verification Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Verification File](actions/upload-verification-file.md) | create | Creates a bulk verification upload in MyEmailVerifier. |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves remaining verification credits from MyEmailVerifier. |

### Email Analysis Result

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Email](actions/analyze-email.md) | read | Analyzes an email address in MyEmailVerifier. |

### Email Analysis Service Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Analysis Status](actions/get-email-analysis-status.md) | read | Retrieves email analysis service status from MyEmailVerifier. |

### Email Verification Result

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Retrieves an email verification result from MyEmailVerifier by address. |

