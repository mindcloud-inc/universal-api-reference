# <img src="https://images.mindcloud.co/apps/icons/0x0_1780952846886.png" alt="Bouncify logo" width="28" height="28"> Bouncify: Universal API

Verify individual emails, upload and manage Bouncify bulk verification jobs, and download bulk verification results.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bouncify/latest
- **Category:** Communication / Email Communications
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bouncify.io
- **Vendor API docs:** https://bouncify.io/docs/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Account Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves credit balance information from Bouncify. |

### Bulk Job Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Job Status](actions/check-job-status.md) | read | Retrieves bulk email list job status from Bouncify. |

### Bulk Verification Job

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Bulk Email List](actions/delete-bulk-email-list.md) | delete | Deletes a bulk email list from Bouncify. |
| [Start Verifying Bulk List](actions/start-verifying-bulk-list.md) | update | Starts verifying a bulk email list in Bouncify. |
| [Upload Bulk Email List](actions/upload-bulk-email-list.md) | create | Uploads a bulk email list to Bouncify. |

### Bulk Verification Result

| Action | Operation | Description |
| --- | --- | --- |
| [Download Verification Result](actions/download-verification-result.md) | read | Downloads a bulk verification result from Bouncify. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Validates an email address with Bouncify. |

