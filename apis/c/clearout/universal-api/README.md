# <img src="https://images.mindcloud.co/apps/icons/clearout_1774375888108.png" alt="Clearout logo" width="28" height="28"> Clearout: Universal API

Verify emails, find contacts, and enrich company domains with Clearout's REST API

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clearout/latest
- **Category:** Communication / Email Communications
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://clearout.io
- **Vendor API docs:** https://docs.clearout.io/developers/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Available Credits](actions/get-available-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearout/actions/get-available-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Reverse Lookup Domain](actions/reverse-lookup-domain.md) | read | Retrieves company lead information from Clearout by domain. |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Available Credits](actions/get-available-credits.md) | read | Retrieves available credits from your Clearout account. |

### Domain Mx Record

| Action | Operation | Description |
| --- | --- | --- |
| [Find MX Records](actions/find-mx-records.md) | read | Retrieves MX records for a domain from Clearout. |

### Domain Whois

| Action | Operation | Description |
| --- | --- | --- |
| [Find Whois](actions/find-whois.md) | read | Retrieves Whois records for a domain from Clearout. |

### Email Finder Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Bulk Email Finder Batch](actions/cancel-bulk-email-finder-batch.md) | update | Cancels a running bulk email finder batch in Clearout. |
| [Create Bulk Email Finder Batch](actions/create-bulk-email-finder-batch.md) | create | Creates a bulk email finder batch in Clearout. |
| [Download Bulk Email Finder Result](actions/download-bulk-email-finder-result.md) | read | Retrieves a bulk email finder result download from Clearout. |
| [Get Bulk Email Finder Batch Status](actions/get-bulk-email-finder-batch-status.md) | read | Retrieves bulk email finder batch status from Clearout. |
| [Remove Bulk Email Finder List](actions/remove-bulk-email-finder-list.md) | delete | Deletes a bulk email finder list from Clearout. |

### Email Finder Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instant Email Finder Status](actions/get-instant-email-finder-status.md) | read | Retrieves instant email finder queue status from Clearout. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Business Email](actions/verify-business-email.md) | read | Retrieves business email verification results from Clearout. |
| [Verify Catch-All Email](actions/verify-catch-all-email.md) | read | Retrieves catch-all email verification results from Clearout. |
| [Verify Disposable Email](actions/verify-disposable-email.md) | read | Retrieves disposable email verification results from Clearout. |
| [Verify Email Instantly](actions/verify-email-instantly.md) | read | Retrieves instant email verification results from Clearout. |
| [Verify Free Email](actions/verify-free-email.md) | read | Retrieves free email verification results from Clearout. |
| [Verify Gibberish Email](actions/verify-gibberish-email.md) | read | Retrieves gibberish email verification results from Clearout. |
| [Verify Role Email](actions/verify-role-email.md) | read | Retrieves role email verification results from Clearout. |

### Email Verification Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Bulk Email Verification Batch](actions/cancel-bulk-email-verification-batch.md) | update | Cancels a running bulk email verification batch in Clearout. |
| [Create Bulk Email Verification Batch](actions/create-bulk-email-verification-batch.md) | create | Creates a bulk email verification batch in Clearout. |
| [Delete Bulk Email Verification Result](actions/delete-bulk-email-verification-result.md) | delete | Deletes a bulk email verification result from Clearout. |
| [Download Bulk Email Verification Result](actions/download-bulk-email-verification-result.md) | read | Retrieves a bulk email verification result download from Clearout. |
| [Get Bulk Email Verification Batch Status](actions/get-bulk-email-verification-batch-status.md) | read | Retrieves bulk email verification batch status from Clearout. |

### Found Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Find Email Instantly](actions/find-email-instantly.md) | read | Finds contact email addresses in Clearout instantly. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Reverse Lookup Email Address](actions/reverse-lookup-email-address.md) | read | Retrieves lead information from Clearout by email address. |
| [Reverse Lookup LinkedIn Profile](actions/reverse-lookup-linked-in-profile.md) | read | Retrieves lead information from Clearout by LinkedIn profile URL. |

