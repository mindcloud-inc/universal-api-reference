# <img src="https://images.mindcloud.co/apps/icons/validto-icon_1774989422131.png" alt="validTo logo" width="28" height="28"> validTo: Universal API

Validate email addresses and manage bulk verification lists

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/validTo/latest
- **Category:** Communication / Email Communications
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://validto.com/
- **Vendor API docs:** https://validto.readme.io/reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/validTo/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Bulk Validation List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Validation List](actions/create-bulk-validation-list.md) | create | Creates a bulk validation list in validTo. |
| [Delete Bulk Validation List](actions/delete-bulk-validation-list.md) | delete | Deletes a bulk validation list from validTo. |
| [Get Bulk Validation Progress](actions/get-bulk-validation-progress.md) | read | Retrieves bulk validation progress from validTo. |
| [Start Bulk Validation](actions/start-bulk-validation.md) | update | Starts a bulk validation list in validTo. |

### Bulk Validation Results

| Action | Operation | Description |
| --- | --- | --- |
| [Download Bulk Validation Results](actions/download-bulk-validation-results.md) | read | Retrieves bulk validation results from validTo. |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves your credit balance from validTo. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email Address](actions/verify-email-address.md) | read | Verifies an email address with validTo. |

