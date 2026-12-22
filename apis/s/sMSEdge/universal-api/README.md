# <img src="https://images.mindcloud.co/apps/icons/favicon_1777311195511.png" alt="SMSEdge logo" width="28" height="28"> SMSEdge: Universal API

Send SMS campaigns, manage contacts, and track delivery performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSEdge/latest
- **Category:** Support / Contact Center
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smsedge.com
- **Vendor API docs:** https://developers.smsedge.io/reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Details](actions/get-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSEdge/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automations](actions/get-automations.md) | read | Retrieves automation records and details from SMSEdge. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaigns](actions/get-campaigns.md) | read | Retrieves campaign records and details from SMSEdge. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in a SMSEdge list. |
| [Delete Contacts](actions/delete-contacts.md) | delete | Deletes contacts from a SMSEdge list. |
| [Get Contacts](actions/get-contacts.md) | read | Retrieves contact records and details from SMSEdge. |
| [Get Unsubscribed Numbers](actions/get-unsubscribed-numbers.md) | read | Retrieves unsubscribed phone numbers from SMSEdge. |
| [Resubscribe Number](actions/resubscribe-number.md) | delete | Resubscribes a phone number in SMSEdge. |
| [Unsubscribe Number](actions/unsubscribe-number.md) | create | Unsubscribes a phone number in SMSEdge. |
| [Verify Number Format](actions/verify-number-format.md) | read | Verifies phone number format in SMSEdge. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [Get Countries](actions/get-countries.md) | read | Retrieves country reference data from SMSEdge. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in SMSEdge. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from SMSEdge. |
| [Get List Details](actions/get-list-details.md) | read | Retrieves details for a list in SMSEdge. |
| [Get Lists](actions/get-lists.md) | read | Retrieves lists and their details from SMSEdge. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze SMS Text](actions/analyze-sms-text.md) | read | Analyzes SMS text before sending in SMSEdge. |
| [Get SMS Message Details](actions/get-sms-message-details.md) | read | Retrieves sent SMS details from SMSEdge. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sending Reports](actions/get-sending-reports.md) | read | Retrieves SMS sending reports from SMSEdge. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Get Routes](actions/get-routes.md) | read | Retrieves available routing options from SMSEdge. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get HTTP Status Codes](actions/get-http-status-codes.md) | read | Retrieves HTTP status codes from SMSEdge. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves API user details from SMSEdge. |

