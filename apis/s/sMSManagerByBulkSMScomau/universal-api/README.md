# <img src="https://images.mindcloud.co/apps/icons/sms-manager-by-bulk-sms_1782741120814.png" alt="SMS Manager by BulkSMS.com.au logo" width="28" height="28"> SMS Manager by BulkSMS.com.au: Universal API

SMS Manager by BulkSMS.com.au provides a REST API for validating API keys, checking account context, managing SMS account resources, and sending SMS through the SMS Manager v2 platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSManagerByBulkSMScomau/latest
- **Category:** Support / Contact Center
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smsmanager.com.au/
- **Vendor API docs:** https://smsmanager.com.au/v2/api_docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Key](actions/verify-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSManagerByBulkSMScomau/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Accessible Accounts](actions/list-accessible-accounts.md) | read |  |
| [List Shared Accounts](actions/list-shared-accounts.md) | read |  |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Key](actions/verify-api-key.md) | read |  |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Configuration](actions/get-client-configuration.md) | read |  |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Settings](actions/get-account-settings.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Export Contacts](actions/export-contacts.md) | read |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Get Message Recipients](actions/get-message-recipients.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Group Contacts](actions/list-group-contacts.md) | read |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [List Chat Conversations](actions/list-chat-conversations.md) | read |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Contact Fields](actions/list-custom-contact-fields.md) | read |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sample Automation Event Data](actions/get-sample-automation-event-data.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Pending Invitations](actions/get-my-pending-invitations.md) | read |  |
| [List Pending Invitations](actions/list-pending-invitations.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [View Invoice](actions/view-invoice.md) | read |  |

### Keywords

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword](actions/get-keyword.md) | read |  |
| [List Keywords](actions/list-keywords.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Export Message History](actions/export-message-history.md) | read |  |
| [Get Chat Message History](actions/get-chat-message-history.md) | read |  |
| [Get Message](actions/get-message.md) | read |  |
| [Get Message Details](actions/get-message-details.md) | read |  |
| [Get Message History](actions/get-message-history.md) | read |  |
| [Get Message Replies](actions/get-message-replies.md) | read |  |
| [List Incoming Messages](actions/list-incoming-messages.md) | read |  |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Details](actions/get-payment-details.md) | read |  |
| [Get Stored Payment Cards](actions/get-stored-payment-cards.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auto Top-Up Settings](actions/get-auto-top-up-settings.md) | read |  |
| [List Credit Purchase History](actions/list-credit-purchase-history.md) | read |  |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Available Permissions](actions/get-available-permissions.md) | read |  |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blocked Number](actions/get-blocked-number.md) | read |  |
| [List Blocked Numbers](actions/list-blocked-numbers.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Statistics](actions/get-message-statistics.md) | read |  |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [List Credit Packages](actions/list-credit-packages.md) | read |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation Subscription](actions/get-automation-subscription.md) | read |  |
| [List Automation Subscriptions](actions/list-automation-subscriptions.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read |  |

