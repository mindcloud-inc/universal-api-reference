# <img src="https://images.mindcloud.co/apps/icons/use-inbox_1776693472932.png" alt="UseINBOX logo" width="28" height="28"> UseINBOX: Universal API

Email marketing API for managing INBOX campaigns, senders, newsletters, contacts, contact lists, groups, custom fields, and segments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/useINBOX/latest
- **Category:** Communication / Email Communications
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.useinbox.com/
- **Vendor API docs:** https://developers.useinbox.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Campaigns](actions/get-all-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/get-all-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token](actions/get-token.md) | read | Retrieves an access token from UseINBOX. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign With Custom HTML](actions/create-campaign-with-custom-html.md) | create | Creates a campaign from custom HTML in UseINBOX. |
| [Create Campaign With Newsletter](actions/create-campaign-with-newsletter.md) | create | Creates a campaign from a newsletter in UseINBOX. |
| [Get All Campaigns](actions/get-all-campaigns.md) | read | Retrieves campaigns from UseINBOX. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from UseINBOX. |

### Contact Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Add Single Contact To List](actions/add-single-contact-to-list.md) | create | Adds a contact to a list in UseINBOX. |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a contact list in UseINBOX. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from UseINBOX. |
| [Delete Single Contact From List](actions/delete-single-contact-from-list.md) | delete | Deletes a contact from a list in UseINBOX. |
| [Get All Contact Lists](actions/get-all-contact-lists.md) | read | Retrieves contact lists from UseINBOX. |
| [Get Contact Import Status](actions/get-contact-import-status.md) | read | Retrieves contact import status from UseINBOX. |
| [Import Contacts To List](actions/import-contacts-to-list.md) | create | Imports contacts into a list in UseINBOX. |
| [Replace Contact List](actions/replace-contact-list.md) | update | Replaces an existing contact list in UseINBOX. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in UseINBOX. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Change Contact Status](actions/change-contact-status.md) | update | Updates a contact's status in UseINBOX. |
| [Get All Contacts](actions/get-all-contacts.md) | read | Retrieves contacts from UseINBOX. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from UseINBOX. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in UseINBOX. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a custom field in UseINBOX. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes an existing custom field from UseINBOX. |
| [Get All Custom Fields](actions/get-all-custom-fields.md) | read | Retrieves custom fields from UseINBOX. |
| [Replace Custom Field](actions/replace-custom-field.md) | update | Replaces an existing custom field in UseINBOX. |
| [Update Custom Field](actions/update-custom-field.md) | update | Updates an existing custom field in UseINBOX. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a group in UseINBOX. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from UseINBOX. |
| [Get All Groups](actions/get-all-groups.md) | read | Retrieves groups from UseINBOX. |
| [Replace Group](actions/replace-group.md) | update | Replaces an existing group in UseINBOX. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in UseINBOX. |

### Newsletters

| Action | Operation | Description |
| --- | --- | --- |
| [Create Newsletter](actions/create-newsletter.md) | create | Creates a newsletter in UseINBOX. |
| [Delete Newsletter](actions/delete-newsletter.md) | delete | Deletes an existing newsletter from UseINBOX. |
| [Get All Newsletters](actions/get-all-newsletters.md) | read | Retrieves newsletters from UseINBOX. |
| [Get Newsletter](actions/get-newsletter.md) | read | Retrieves a newsletter from UseINBOX. |
| [Replace Newsletter](actions/replace-newsletter.md) | update | Replaces an existing newsletter in UseINBOX. |
| [Update Newsletter](actions/update-newsletter.md) | update | Updates an existing newsletter in UseINBOX. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from UseINBOX. |
| [Get All Segments](actions/get-all-segments.md) | read | Retrieves segments from UseINBOX. |

### Senders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sender](actions/create-sender.md) | create | Creates a sender in UseINBOX. |
| [Delete Sender](actions/delete-sender.md) | delete | Deletes an existing sender from UseINBOX. |
| [Get All Senders](actions/get-all-senders.md) | read | Retrieves senders from UseINBOX. |
| [Replace Sender](actions/replace-sender.md) | update | Replaces an existing sender in UseINBOX. |
| [Update Sender](actions/update-sender.md) | update | Updates an existing sender in UseINBOX. |

