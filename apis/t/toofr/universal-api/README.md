# <img src="https://images.mindcloud.co/apps/icons/toofr_1776790044210.png" alt="Toofr logo" width="28" height="28"> Toofr: Universal API

Toofr, now FindEmails, provides email discovery, verification, company-domain lookup, list management, and prospect enrichment APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/toofr/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.findemails.com
- **Vendor API docs:** https://developer.findemails.com/?from=explinks.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Domain](actions/get-company-domain.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toofr/actions/get-company-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyName": "Ava Chen"
  }
}'
```

## Actions (24)

### Bulk Email List Record Job

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Email List Records](actions/bulk-create-email-list-records.md) | create | Creates multiple email list records in Toofr. |

### Company Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Classify Company](actions/classify-company.md) | read | Retrieves company classification details from Toofr. |

### Company Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Domain](actions/get-company-domain.md) | read | Retrieves a company's domain from Toofr. |

### Company Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Prospects](actions/get-company-prospects.md) | read | Retrieves prospects for a company from Toofr. |

### Company Prospect List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company Prospect List](actions/create-company-prospect-list.md) | create | Creates a company prospect list in Toofr. |

### Email Guess

| Action | Operation | Description |
| --- | --- | --- |
| [Guess Email](actions/guess-email.md) | read | Guesses a prospect's email address in Toofr. |
| [Queue Email Guess](actions/queue-email-guess.md) | create | Queues an email guess in Toofr for callback delivery. |

### Email List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email List](actions/create-email-list.md) | create | Creates a new email list in Toofr. |
| [Get Email List](actions/get-email-list.md) | read | Retrieves an email list from Toofr. |
| [List Marketplace Email Lists](actions/list-marketplace-email-lists.md) | read | Retrieves marketplace email lists from Toofr. |
| [List Owned Email Lists](actions/list-owned-email-lists.md) | read | Retrieves owned email lists from Toofr. |

### Email List Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email List Record](actions/create-email-list-record.md) | create | Creates a new email list record in Toofr. |
| [Get Email List Record](actions/get-email-list-record.md) | read | Retrieves an email list record from Toofr. |
| [List Email List Records](actions/list-email-list-records.md) | read | Retrieves email list records from a Toofr list. |

### Email List Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Marketplace Email Lists](actions/search-marketplace-email-lists.md) | read | Finds marketplace email lists in Toofr by search query. |
| [Search Owned Email Lists](actions/search-owned-email-lists.md) | read | Finds owned email lists in Toofr by search query. |

### Email Pattern List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Pattern List](actions/create-email-pattern-list.md) | create | Creates an email pattern list in Toofr. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Queues an email verification in Toofr for callback delivery. |

### Email Verification List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Verification List](actions/create-email-verification-list.md) | create | Creates an email verification list in Toofr. |

### Guess All Processing List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guess All Processing List](actions/create-guess-all-processing-list.md) | create | Creates a guess-all processing list in Toofr. |

### Guess Processing List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guess Processing List](actions/create-guess-processing-list.md) | create | Creates a guess processing list in Toofr. |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Find Prospects](actions/find-prospects.md) | read | Finds prospects in Toofr by title or company. |

### Prospect Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prospect Profile](actions/get-prospect-profile.md) | read | Retrieves a prospect profile from Toofr. |

### Purchased Email List

| Action | Operation | Description |
| --- | --- | --- |
| [Purchase Marketplace List](actions/purchase-marketplace-list.md) | create | Purchases a marketplace email list in Toofr. |

