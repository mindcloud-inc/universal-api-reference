# <img src="https://images.mindcloud.co/apps/icons/favicon-api-emaillistverify-com-48x48_1778269352551.png" alt="EmailListVerify logo" width="28" height="28"> EmailListVerify: Universal API

EmailListVerify validates email deliverability, checks disposable domains and blacklists, finds business contacts, manages bulk verification jobs, checks inbox placement tests, and reports account credits through its documented REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailListVerify/latest
- **Category:** Marketing
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://emaillistverify.com
- **Vendor API docs:** https://api.emaillistverify.com/api-doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailListVerify/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Blacklist Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Blacklists](actions/check-blacklists.md) | read | Checks IP or domain blacklists in EmailListVerify. |

### Contact Email

| Action | Operation | Description |
| --- | --- | --- |
| [Find Contact Email](actions/find-contact-email.md) | read | Finds a contact email in EmailListVerify by name or domain. |

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves your available credits from EmailListVerify. |

### Disposable Domain Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Disposable Domain](actions/check-disposable-domain.md) | read | Checks whether a domain is disposable in EmailListVerify. |

### Email List

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Email List](actions/delete-email-list.md) | delete | Deletes a finished email list from EmailListVerify. |
| [Get Email List Progress](actions/get-email-list-progress.md) | read | Retrieves email list verification progress from EmailListVerify. |
| [Upload Email List](actions/upload-email-list.md) | create | Uploads an email list for verification in EmailListVerify. |

### Email List Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Email List](actions/download-email-list.md) | read | Downloads a finished email list from EmailListVerify. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Retrieves email deliverability status from EmailListVerify. |
| [Verify Email Detailed](actions/verify-email-detailed.md) | read | Retrieves detailed email deliverability results from EmailListVerify. |

### Email Verification Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Verification Job](actions/create-email-verification-job.md) | create | Creates an asynchronous email verification job in EmailListVerify. |
| [Get Email Verification Job](actions/get-email-verification-job.md) | read | Retrieves email verification job status and results from EmailListVerify. |

### Inbox Placement Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox Placement Test](actions/create-inbox-placement-test.md) | create | Creates an inbox placement test in EmailListVerify. |
| [Get Inbox Placement Test](actions/get-inbox-placement-test.md) | read | Retrieves inbox placement test status and results from EmailListVerify. |

