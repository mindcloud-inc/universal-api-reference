# <img src="https://images.mindcloud.co/apps/icons/email-verifyio_1775146925526.png" alt="EmailVerify.io logo" width="28" height="28"> EmailVerify.io: Universal API

Verify single emails, launch bulk email verification tasks, fetch bulk verification results, check account credits, and find likely business email addresses through the documented EmailVerify.io API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailVerifyio/latest
- **Category:** Communication / Email Communications
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.emailverify.io/
- **Vendor API docs:** https://www.emailverify.io/api/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Email](actions/validate-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailVerifyio/actions/validate-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (5)

### Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Check Account Balance](actions/check-account-balance.md) | read | Retrieves account balance details from EmailVerify.io. |

### Bulk Verification Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Verification Result](actions/get-bulk-verification-result.md) | read | Retrieves a bulk verification task result from EmailVerify.io. |

### Bulk Verification Task

| Action | Operation | Description |
| --- | --- | --- |
| [Start Bulk Verification Task](actions/start-bulk-verification-task.md) | create | Creates a bulk verification task in EmailVerify.io. |

### Business Email Match

| Action | Operation | Description |
| --- | --- | --- |
| [Find Business Email](actions/find-business-email.md) | read | Finds a business email in EmailVerify.io by name and domain. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Validates an email address with EmailVerify.io. |

