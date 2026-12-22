# <img src="https://images.mindcloud.co/apps/icons/dit-lead_1775067786842.png" alt="DitLead logo" width="28" height="28"> DitLead: Universal API

DitLead is a multi-channel outreach platform with contacts, lists, campaigns, mailbox health checks, email verification, and webhook automation APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ditLead/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ditlead.com
- **Vendor API docs:** https://ditlead.com/developer/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Key](actions/validate-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyType": "platform"
  }
}'
```

## Actions (30)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key](actions/validate-api-key.md) | read |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaigns](actions/get-campaigns.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To List](actions/add-contact-to-list.md) | update |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Get Contacts](actions/get-contacts.md) | read |  |
| [Remove Contact From List](actions/remove-contact-from-list.md) | update |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Check Mailbox DKIM](actions/check-mailbox-dkim.md) | read |  |
| [Check Mailbox DMARC](actions/check-mailbox-dmarc.md) | read |  |
| [Check Mailbox SPF](actions/check-mailbox-spf.md) | read |  |
| [Create List](actions/create-list.md) | create |  |
| [Create Mailbox](actions/create-mailbox.md) | create |  |
| [Delete List](actions/delete-list.md) | delete |  |
| [Delete Mailbox](actions/delete-mailbox.md) | delete |  |
| [Get List](actions/get-list.md) | read |  |
| [Get Lists](actions/get-lists.md) | read |  |
| [Get Mailbox](actions/get-mailbox.md) | read |  |
| [Get Mailbox Insight](actions/get-mailbox-insight.md) | read |  |
| [Get Mailboxes](actions/get-mailboxes.md) | read |  |
| [Reconnect Mailbox](actions/reconnect-mailbox.md) | update |  |
| [Send Warming Emails](actions/send-warming-emails.md) | update |  |
| [Set Mailbox Warming](actions/set-mailbox-warming.md) | update |  |
| [Update Mailbox](actions/update-mailbox.md) | update |  |
| [Validate Mailbox SMTP IMAP](actions/validate-mailbox-smtp-imap.md) | read |  |
| [Verify Email](actions/verify-email.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create |  |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete |  |
| [Get Webhook Subscription](actions/get-webhook-subscription.md) | read |  |

