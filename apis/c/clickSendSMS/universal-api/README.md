# <img src="https://images.mindcloud.co/apps/icons/click-send_1772727340356.png" alt="ClickSend SMS logo" width="28" height="28"> ClickSend SMS: Universal API

ClickSend SMS is a messaging API for sending, receiving, and managing global SMS workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clickSendSMS/latest
- **Category:** Support / Contact Center
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clicksend.com
- **Vendor API docs:** https://developers.clicksend.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Calculate SMS Campaign Price](actions/calculate-sms-campaign-price.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickSendSMS/actions/calculate-sms-campaign-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Alpha Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Request Alpha Tag](actions/request-alpha-tag.md) | create | Requests a new alpha tag in ClickSend SMS. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in a ClickSend SMS list. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a ClickSend SMS list. |

### Contact Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Contacts](actions/import-contacts.md) | create | Imports contacts into a ClickSend SMS list. |

### Inbound Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbound SMS](actions/get-inbound-sms.md) | read | Retrieves an inbound SMS message from ClickSend SMS. |
| [List Inbound SMS](actions/list-inbound-sms.md) | read | Retrieves inbound SMS messages from ClickSend SMS. |
| [Mark Inbound SMS as Read](actions/mark-inbound-sms-as-read.md) | update | Marks inbound SMS messages as read in ClickSend SMS. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new contact list in ClickSend SMS. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from ClickSend SMS. |

### Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Numbers](actions/list-numbers.md) | read | Retrieves dedicated numbers from ClickSend SMS. |

### Sms Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel SMS Campaign](actions/cancel-sms-campaign.md) | update | Cancels an existing SMS campaign in ClickSend SMS. |
| [Get SMS Campaign](actions/get-sms-campaign.md) | read | Retrieves an SMS campaign from ClickSend SMS. |
| [List SMS Campaigns](actions/list-sms-campaigns.md) | read | Retrieves SMS campaigns from ClickSend SMS. |
| [Send SMS Campaign](actions/send-sms-campaign.md) | create | Creates and sends an SMS campaign in ClickSend SMS. |
| [Update SMS Campaign](actions/update-sms-campaign.md) | update | Updates an existing SMS campaign in ClickSend SMS. |

### Sms Campaign Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate SMS Campaign Price](actions/calculate-sms-campaign-price.md) | read | Calculates SMS campaign pricing in ClickSend SMS. |

### Sms History

| Action | Operation | Description |
| --- | --- | --- |
| [List SMS History](actions/list-sms-history.md) | read | Retrieves SMS history from ClickSend SMS. |

### Sms History Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export SMS History](actions/export-sms-history.md) | read | Exports SMS history from ClickSend SMS. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel SMS](actions/cancel-sms.md) | update | Cancels an SMS message in ClickSend SMS. |
| [Send SMS](actions/send-sms.md) | create | Creates a new SMS message in ClickSend SMS. |

### Sms Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate SMS Price](actions/calculate-sms-price.md) | read | Calculates SMS pricing in ClickSend SMS. |

### Sms Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Receipt](actions/get-sms-receipt.md) | read | Retrieves an SMS receipt from ClickSend SMS. |
| [List SMS Receipts](actions/list-sms-receipts.md) | read | Retrieves SMS receipts from ClickSend SMS. |
| [Mark SMS Receipt As Read](actions/mark-sms-receipt-as-read.md) | update | Marks SMS receipts as read in ClickSend SMS. |

### Sms Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Template](actions/create-sms-template.md) | create | Creates a new SMS template in ClickSend SMS. |
| [Delete SMS Template](actions/delete-sms-template.md) | delete | Deletes an existing SMS template from ClickSend SMS. |
| [Get SMS Template](actions/get-sms-template.md) | read | Retrieves an SMS template from ClickSend SMS. |
| [List SMS Templates](actions/list-sms-templates.md) | read | Retrieves SMS templates from ClickSend SMS. |
| [Update SMS Template](actions/update-sms-template.md) | update | Updates an existing SMS template in ClickSend SMS. |

