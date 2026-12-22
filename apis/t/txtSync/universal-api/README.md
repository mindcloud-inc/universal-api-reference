# <img src="https://images.mindcloud.co/apps/icons/txt-sync_1774295767637.png" alt="TxtSync logo" width="28" height="28"> TxtSync: Universal API

Send SMS, manage contacts, and run text campaigns

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/txtSync/latest
- **Category:** Support / Contact Center
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://txtsync.com/
- **Vendor API docs:** https://docs.txtsync.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get System Report](actions/get-system-report.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/txtSync/actions/get-system-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Campaign](actions/activate-campaign.md) | update | Activates an existing campaign in TxtSync. |
| [Add Campaign Connection](actions/add-campaign-connection.md) | create | Adds recipients to a campaign in TxtSync. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in TxtSync. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a specific campaign from TxtSync. |
| [Get Campaign Report](actions/get-campaign-report.md) | read | Retrieves a campaign report from TxtSync. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from TxtSync. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Check Contact Duplicates](actions/check-contact-duplicates.md) | read | Retrieves duplicate contact matches from TxtSync. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in TxtSync. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from TxtSync. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a specific contact from TxtSync. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from TxtSync. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in TxtSync. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List SMS](actions/list-sms.md) | read | Retrieves SMS messages from TxtSync. |
| [Preview SMS](actions/preview-sms.md) | read | Previews an SMS message in TxtSync. |
| [Send Bulk SMS](actions/send-bulk-sms.md) | create | Creates bulk SMS messages in TxtSync. |
| [Send Single SMS](actions/send-single-sms.md) | create | Creates a single SMS message in TxtSync. |

### System Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Report](actions/get-system-report.md) | read | Retrieves the system report from TxtSync. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Tags](actions/add-contact-tags.md) | create | Adds tags to a contact in TxtSync. |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in TxtSync. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from TxtSync. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a specific tag from TxtSync. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves tags associated with a contact in TxtSync. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from TxtSync. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in TxtSync. |

