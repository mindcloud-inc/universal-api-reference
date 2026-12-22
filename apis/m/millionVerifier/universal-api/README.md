# <img src="https://images.mindcloud.co/apps/icons/id5bze8x-sq-1774635901315_1774635907782.png" alt="MillionVerifier logo" width="28" height="28"> MillionVerifier: Universal API

Verify emails, upload bulk lists, and download verification reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/millionVerifier/latest
- **Category:** Communication / Email Communications
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.millionverifier.com/
- **Vendor API docs:** https://developer.millionverifier.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Credits](actions/get-api-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/get-api-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Api Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Credits](actions/get-api-credits.md) | read | Retrieves available API credits from MillionVerifier. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Verifies an email address in MillionVerifier. |

### Verification File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Verification File](actions/delete-verification-file.md) | delete | Deletes a verification file from MillionVerifier. |
| [Get Verification File](actions/get-verification-file.md) | read | Retrieves a verification file from MillionVerifier. |
| [List Verification Files](actions/list-verification-files.md) | read | Retrieves verification files from MillionVerifier. |
| [Stop Verification File](actions/stop-verification-file.md) | update | Stops a verification file in MillionVerifier. |
| [Upload Verification File](actions/upload-verification-file.md) | create | Uploads a verification file to MillionVerifier. |

### Verification Report

| Action | Operation | Description |
| --- | --- | --- |
| [Download Verification Report](actions/download-verification-report.md) | read | Downloads a verification report from MillionVerifier. |

