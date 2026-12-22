# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1777051940862.png" alt="MailerCheck logo" width="28" height="28"> MailerCheck: Universal API

Verify email addresses and manage email verification lists.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailerCheck/latest
- **Category:** Communication / Email Communications
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mailercheck.com/
- **Vendor API docs:** https://developers.mailercheck.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves current account details from MailerCheck. |

### Async Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Email Result](actions/get-async-email-result.md) | read | Retrieves an asynchronous email verification result from MailerCheck. |
| [Verify Single Email Async](actions/verify-single-email-async.md) | create | Creates an asynchronous email verification request in MailerCheck. |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves account credit balance from MailerCheck. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Single Email](actions/verify-single-email.md) | read | Retrieves a real-time email verification result from MailerCheck. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the current user from MailerCheck. |

### Verification List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Verification List](actions/create-verification-list.md) | create | Creates a verification list in MailerCheck. |
| [Delete Verification List](actions/delete-verification-list.md) | delete | Deletes a verification list from MailerCheck. |
| [Get Verification List](actions/get-verification-list.md) | read | Retrieves a verification list from MailerCheck. |
| [List Verification Lists](actions/list-verification-lists.md) | read | Retrieves all verification lists from MailerCheck. |
| [Start List Verification](actions/start-list-verification.md) | update | Starts verification for a list in MailerCheck. |

### Verification Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Verification List Results](actions/get-verification-list-results.md) | read | Retrieves verification results for a list from MailerCheck. |

