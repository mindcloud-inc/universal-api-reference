# <img src="https://images.mindcloud.co/apps/icons/dripcel_1774994899530.png" alt="Dripcel logo" width="28" height="28"> Dripcel: Universal API

Dripcel through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dripcel/latest
- **Category:** Marketing
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dripcel.com
- **Vendor API docs:** https://docs.dripcel.com/API/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dripcel/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves the credit balance from Dripcel. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Dripcel by ID. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Dripcel. |

### Compliance Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Cell Numbers](actions/check-cell-numbers.md) | create | Checks whether cell numbers can receive a Dripcel campaign. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags to Contact](actions/add-tags-to-contact.md) | update | Updates a contact to add tags in Dripcel. |
| [Bulk Update Contacts](actions/bulk-update-contacts.md) | update | Updates contacts in Dripcel in bulk. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Dripcel by cell number. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Dripcel by cell number. |
| [Opt Out Contact](actions/opt-out-contact.md) | update | Updates a contact to opt out of multiple Dripcel campaigns. |
| [Opt Out Contact from Campaign](actions/opt-out-contact-from-campaign.md) | update | Updates a contact to opt out of one Dripcel campaign. |
| [Remove Tags from Contact](actions/remove-tags-from-contact.md) | update | Updates a contact to remove tags in Dripcel. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Dripcel. |
| [Update Contacts](actions/update-contacts.md) | update | Updates contacts in Dripcel, creating missing contacts when needed. |
| [Upload Contacts](actions/upload-contacts.md) | create | Creates new contacts in Dripcel. |

### Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [List Deliveries](actions/list-deliveries.md) | read | Retrieves deliveries from Dripcel. |

### Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Search Replies](actions/search-replies.md) | read | Finds replies in Dripcel. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Sale](actions/upload-sale.md) | create | Creates a sale in Dripcel. |
| [Upload Sales](actions/upload-sales.md) | create | Creates sales in Dripcel in bulk. |

### Send

| Action | Operation | Description |
| --- | --- | --- |
| [Send Bulk Email](actions/send-bulk-email.md) | create | Creates a bulk email send in Dripcel. |
| [Send SMS](actions/send-sms.md) | create | Creates a single SMS send in Dripcel. |

### Send Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Send Log](actions/get-send-log.md) | read | Retrieves a send log from Dripcel by ID. |
| [Search Send Logs](actions/search-send-logs.md) | read | Finds send logs in Dripcel. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes a tag from Dripcel by ID. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Dripcel by ID. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Dripcel. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves email templates from Dripcel. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Search Transactions](actions/search-transactions.md) | read | Finds buyer transactions in Dripcel Exchange. |
| [Update Transaction Status](actions/update-transaction-status.md) | update | Updates a buyer transaction status in Dripcel Exchange. |

