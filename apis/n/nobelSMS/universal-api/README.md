# <img src="https://images.mindcloud.co/apps/icons/193ef207-80a1-4661-857c-1f5457662d48-0_1776093507257.png" alt="NobelSMS logo" width="28" height="28"> NobelSMS: Universal API

Send campaigns, automate notifications, and manage SMS delivery with NobelSMS

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nobelSMS/latest
- **Category:** Support / Contact Center
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nobelsms.com
- **Vendor API docs:** https://api.nobelsms.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Balances](actions/list-balances.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/list-balances/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves a balance from NobelSMS by ID. |
| [List Balances](actions/list-balances.md) | read | Retrieves balances from NobelSMS. |

### Blacklistentry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blacklist Entry](actions/create-blacklist-entry.md) | create | Creates a new blacklist entry in NobelSMS. |
| [Delete Blacklist Entry](actions/delete-blacklist-entry.md) | delete | Deletes a blacklist entry from NobelSMS. |
| [List Blacklist Entries](actions/list-blacklist-entries.md) | read | Retrieves blacklist entries from NobelSMS. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in NobelSMS. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from NobelSMS. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from NobelSMS by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from NobelSMS. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in NobelSMS. |

### Smstemplate

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Template](actions/create-sms-template.md) | create | Creates a new SMS template in NobelSMS. |
| [Delete SMS Template](actions/delete-sms-template.md) | delete | Deletes an existing SMS template from NobelSMS. |
| [Get SMS Template](actions/get-sms-template.md) | read | Retrieves an SMS template from NobelSMS by ID. |
| [List SMS Templates](actions/list-sms-templates.md) | read | Retrieves SMS templates from NobelSMS. |
| [Update SMS Template](actions/update-sms-template.md) | update | Updates an existing SMS template in NobelSMS. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in NobelSMS. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from NobelSMS. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from NobelSMS by ID. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from NobelSMS. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in NobelSMS. |

