# <img src="https://images.mindcloud.co/apps/icons/images-11_1774548610248.jpeg" alt="Notifyre SMS logo" width="28" height="28"> Notifyre SMS: Universal API

Send, receive, and manage SMS, MMS, fax, and address book workflows with Notifyre's public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/notifyreSMS/latest
- **Category:** Support / Contact Center
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://notifyre.com
- **Vendor API docs:** https://docs.notifyre.com/api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download MMS Reply](actions/download-mms-reply.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/download-mms-reply/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "replyId": "string"
  }
}'
```

## Actions (29)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Notifyre. |
| [Delete Contacts](actions/delete-contacts.md) | delete | Deletes selected contacts from Notifyre address book. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Notifyre address book. |
| [List Contacts](actions/list-contacts.md) | read | Finds contacts in Notifyre by search filters. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Notifyre. |

### Contact Group Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts To Groups](actions/add-contacts-to-groups.md) | update | Adds contacts to groups in Notifyre. |
| [Remove Contacts From Group](actions/remove-contacts-from-group.md) | update | Removes contacts from a Notifyre group. |

### Fax

| Action | Operation | Description |
| --- | --- | --- |
| [Send Fax](actions/send-fax.md) | create | Creates a fax message in Notifyre. |

### Fax Cover Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Cover Pages](actions/list-cover-pages.md) | read | Retrieves fax cover pages from Notifyre. |

### Fax Document Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fax Document Status](actions/get-fax-document-status.md) | read | Retrieves fax document status from Notifyre. |

### Fax Document Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Fax Document](actions/upload-fax-document.md) | create | Uploads a fax document to Notifyre. |

### Fax Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Fax Numbers](actions/list-fax-numbers.md) | read | Retrieves available fax numbers from Notifyre. |

### Fax Price

| Action | Operation | Description |
| --- | --- | --- |
| [List Fax Prices](actions/list-fax-prices.md) | read | Retrieves current fax prices from Notifyre. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Notifyre. |
| [Delete Groups](actions/delete-groups.md) | delete | Deletes selected groups from Notifyre address book. |
| [List Groups](actions/list-groups.md) | read | Retrieves contact groups from the Notifyre address book. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Notifyre. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sent SMS](actions/get-sent-sms.md) | read | Retrieves a sent SMS message from Notifyre. |
| [Send SMS](actions/send-sms.md) | create | Creates an SMS message in Notifyre. |

### Mms Reply Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Download MMS Reply](actions/download-mms-reply.md) | read | Downloads an MMS reply attachment from Notifyre. |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [List SMS Prices](actions/list-sms-prices.md) | read | Retrieves current SMS prices from Notifyre. |

### Received Fax

| Action | Operation | Description |
| --- | --- | --- |
| [List Received Faxes](actions/list-received-faxes.md) | read | Retrieves received fax messages from Notifyre. |

### Received Fax Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Download Received Fax](actions/download-received-fax.md) | read | Downloads a received fax from Notifyre. |

### Sent Fax

| Action | Operation | Description |
| --- | --- | --- |
| [List Sent Faxes](actions/list-sent-faxes.md) | read | Retrieves sent fax messages from Notifyre. |

### Sent Fax Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Download Sent Fax](actions/download-sent-fax.md) | read | Downloads a sent fax from Notifyre. |

### Sent Sms Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sent SMS Recipient](actions/get-sent-sms-recipient.md) | read | Retrieves sent SMS recipient details from Notifyre. |

### Sms Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Reply](actions/get-sms-reply.md) | read | Retrieves an SMS reply from Notifyre. |
| [Get SMS Reply V2](actions/get-sms-reply-v2.md) | read | Retrieves an SMS reply from Notifyre with V2 fields. |
| [List SMS Replies](actions/list-sms-replies.md) | read | Retrieves received SMS replies from Notifyre. |

