# <img src="https://images.mindcloud.co/apps/icons/click2mail_1774386868212.png" alt="Click2Mail logo" width="28" height="28"> Click2Mail: Universal API

Manage Click2Mail addresses, documents, proofs, cost estimates, and mail jobs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/click2Mail/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developers.click2mail.com/
- **Vendor API docs:** https://developers.click2mail.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Credit Balance](actions/check-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/check-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Address](actions/create-account-address.md) | create | Creates a new account address in Click2Mail. |
| [List Account Addresses](actions/list-account-addresses.md) | read | Retrieves a list of account addresses from Click2Mail. |
| [Update Account Address](actions/update-account-address.md) | update | Updates an existing account address in Click2Mail. |

### Address Book

| Action | Operation | Description |
| --- | --- | --- |
| [Add Address Book Addresses](actions/add-address-book-addresses.md) | create | Adds addresses to a Click2Mail address book. |
| [Create Address Book](actions/create-address-book.md) | create | Creates a new address book in Click2Mail. |
| [Delete Address Book](actions/delete-address-book.md) | delete | Deletes an address book from Click2Mail. |
| [Get Address Book](actions/get-address-book.md) | read | Retrieves an address book from Click2Mail. |
| [List Address Books](actions/list-address-books.md) | read | Retrieves a list of address books from Click2Mail. |
| [Update Address Book Addresses](actions/update-address-book-addresses.md) | update | Updates addresses in a Click2Mail address book. |

### Address List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Address List Addresses](actions/add-address-list-addresses.md) | create | Adds addresses to a Click2Mail address list. |
| [Add Addresses From Address Book](actions/add-addresses-from-address-book.md) | create | Adds address book addresses to a Click2Mail address list. |
| [Add Addresses To Mailing List](actions/add-addresses-to-mailing-list.md) | create | Adds addresses to a Click2Mail mailing list. |
| [Check Address List Name](actions/check-address-list-name.md) | read | Checks whether an address list name is available in Click2Mail. |
| [Create Address List](actions/create-address-list.md) | create | Creates a new address list in Click2Mail. |
| [Delete Address List](actions/delete-address-list.md) | delete | Deletes an address list from Click2Mail. |
| [Delete Addresses From List](actions/delete-addresses-from-list.md) | delete | Deletes addresses from a Click2Mail list. |
| [Get Address List](actions/get-address-list.md) | read | Retrieves an address list from Click2Mail. |
| [Get Address List Info](actions/get-address-list-info.md) | read | Retrieves address list metadata from Click2Mail. |
| [List Address Lists](actions/list-address-lists.md) | read | Retrieves a list of address lists from Click2Mail. |
| [Update Address List Addresses](actions/update-address-list-addresses.md) | update | Updates addresses in a Click2Mail address list. |

### Cost Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cost Estimate](actions/get-cost-estimate.md) | read | Retrieves a mailing cost estimate from Click2Mail. |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Check Credit Balance](actions/check-credit-balance.md) | read | Retrieves the credit balance from Click2Mail. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Check Document Name](actions/check-document-name.md) | read | Checks whether a document name is available in Click2Mail. |
| [Convert Document To PDF](actions/convert-document-to-pdf.md) | create | Creates a PDF document in Click2Mail. |
| [Create Document](actions/create-document.md) | create | Creates a new document in Click2Mail. |
| [Create Document From URL](actions/create-document-from-url.md) | create | Creates a document in Click2Mail from a URL. |
| [List Documents](actions/list-documents.md) | read | Retrieves a list of documents from Click2Mail. |
| [Merge Document](actions/merge-document.md) | create | Creates a merged document in Click2Mail. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in Click2Mail. |
| [Get Job](actions/get-job.md) | read | Retrieves a job record from Click2Mail. |
| [Get Job Cost](actions/get-job-cost.md) | read | Retrieves job cost details from Click2Mail. |
| [Get Job Info](actions/get-job-info.md) | read | Retrieves detailed job information from Click2Mail. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves a list of jobs from Click2Mail. |
| [Submit Job](actions/submit-job.md) | update | Submits an existing job in Click2Mail. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in Click2Mail. |

### Job Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Documents](actions/list-job-documents.md) | read | Retrieves a list of job documents from Click2Mail. |

### Proof

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Proof](actions/accept-proof.md) | update | Accepts a proof for a Click2Mail job. |
| [Create Proof](actions/create-proof.md) | create | Creates a proof for a Click2Mail job. |
| [Get Proof](actions/get-proof.md) | read | Retrieves a proof file from Click2Mail. |

### Variable Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Variable Data](actions/get-document-variable-data.md) | read | Retrieves variable data for a Click2Mail document. |

