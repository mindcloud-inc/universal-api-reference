# <img src="https://images.mindcloud.co/apps/icons/listclean-icon_1778078672922.png" alt="Listclean logo" width="28" height="28"> Listclean: Universal API

Listclean helps validate individual email addresses, verify email batches, manage uploaded verification lists, download list-cleaning results, and monitor account credits through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/listclean/latest
- **Category:** Communication / Email Communications
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://listclean.xyz/
- **Vendor API docs:** https://api.listclean.xyz/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Remaining Credits](actions/get-remaining-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/listclean/actions/get-remaining-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Account Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Profile](actions/get-account-profile.md) | read | Retrieves account profile details from Listclean. |
| [Update Account Profile](actions/update-account-profile.md) | update | Updates account profile details in Listclean. |

### Batch Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Batch Of Emails](actions/verify-batch-of-emails.md) | create | Verifies up to 3,000 email addresses in Listclean. |

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Remaining Credits](actions/get-remaining-credits.md) | read | Retrieves remaining account credits from Listclean. |

### Csv Upload

| Action | Operation | Description |
| --- | --- | --- |
| [List CSV Uploads](actions/list-csv-uploads.md) | read | Retrieves saved CSV uploads from Listclean. |
| [Start Upload](actions/start-upload.md) | create | Starts a CSV upload in Listclean. |

### Csv Upload Chunk

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Chunk](actions/upload-chunk.md) | update | Uploads a CSV chunk to Listclean. |

### Csv Upload Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Upload Status](actions/get-upload-status.md) | read | Retrieves CSV upload status from Listclean. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email Address](actions/verify-email-address.md) | read | Retrieves an email verification result from Listclean. |

### List Results Csv

| Action | Operation | Description |
| --- | --- | --- |
| [Download List Results As CSV](actions/download-list-results-as-csv.md) | read | Retrieves verification list results as a CSV file from Listclean. |

### List Results Json

| Action | Operation | Description |
| --- | --- | --- |
| [Download List Results As JSON](actions/download-list-results-as-json.md) | read | Retrieves verification list results as JSON from Listclean. |

### Verification List

| Action | Operation | Description |
| --- | --- | --- |
| [Delete List](actions/delete-list.md) | delete | Deletes a verification list from Listclean. |
| [Get List Information](actions/get-list-information.md) | read | Retrieves verification list details from Listclean. |
| [List All Verification Lists](actions/list-all-verification-lists.md) | read | Retrieves all verification lists from Listclean. |

### Verification Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Verification Logs](actions/get-verification-logs.md) | read | Retrieves email verification logs from Listclean. |

