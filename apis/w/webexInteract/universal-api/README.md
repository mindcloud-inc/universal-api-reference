# <img src="https://images.mindcloud.co/apps/icons/webex-interact-icon_1776787928769.png" alt="Webex Interact logo" width="28" height="28"> Webex Interact: Universal API

Send SMS messages, manage contacts and lists, create short links, inspect account metadata, and manage scheduled SMS requests with Webex Interact.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webexInteract/latest
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webexinteract.com/
- **Vendor API docs:** https://docs.webexinteract.com/reference/webex-interact-api-introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve account metadata](actions/retrieve-account-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-account-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve account metadata](actions/retrieve-account-metadata.md) | read | Retrieves account metadata from Webex Interact. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create or update contacts](actions/create-or-update-contacts.md) | create | Creates or updates contacts in Webex Interact. |
| [Delete contact](actions/delete-contact.md) | delete | Deletes an existing contact from Webex Interact. |
| [List contacts in list](actions/list-contacts-in-list.md) | read | Retrieves contacts from a list in Webex Interact. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Create contact list](actions/create-contact-list.md) | create | Creates a new contact list in Webex Interact. |
| [Delete contact list](actions/delete-contact-list.md) | delete | Deletes an existing contact list from Webex Interact. |
| [List contact lists](actions/list-contact-lists.md) | read | Retrieves contact lists from Webex Interact. |

### Scheduled Sms Request

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel scheduled SMS request](actions/cancel-scheduled-sms-request.md) | delete | Cancels a scheduled SMS request in Webex Interact. |
| [List scheduled SMS by created date range](actions/list-scheduled-sms-by-created-date-range.md) | read | Finds scheduled SMS requests in Webex Interact by created date range. |
| [List scheduled SMS by scheduled date range](actions/list-scheduled-sms-by-scheduled-date-range.md) | read | Finds scheduled SMS requests in Webex Interact by scheduled date range. |
| [Retrieve scheduled SMS request](actions/retrieve-scheduled-sms-request.md) | read | Finds a scheduled SMS request in Webex Interact by ID. |

### Sender

| Action | Operation | Description |
| --- | --- | --- |
| [Delete sender](actions/delete-sender.md) | delete | Deletes an existing sender from Webex Interact. |
| [List senders](actions/list-senders.md) | read | Retrieves senders from Webex Interact. |
| [Retrieve sender](actions/retrieve-sender.md) | read | Retrieves a sender from Webex Interact. |

### Shortlink

| Action | Operation | Description |
| --- | --- | --- |
| [Create shortlink](actions/create-shortlink.md) | create | Creates a new shortlink in Webex Interact. |
| [Delete shortlink](actions/delete-shortlink.md) | delete | Deletes an existing shortlink from Webex Interact. |
| [Filter shortlinks](actions/filter-shortlinks.md) | read | Finds shortlinks in Webex Interact by filter criteria. |
| [Retrieve shortlink](actions/retrieve-shortlink.md) | read | Retrieves a shortlink from Webex Interact. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send template SMS](actions/send-template-sms.md) | create | Sends a template SMS from Webex Interact. |
| [Send text SMS](actions/send-text-sms.md) | create | Sends an SMS message from Webex Interact. |
| [Test template SMS](actions/test-template-sms.md) | create | Tests a template SMS in Webex Interact. |

### Sms Test

| Action | Operation | Description |
| --- | --- | --- |
| [Test text SMS](actions/test-text-sms.md) | create | Tests an SMS message in Webex Interact. |

