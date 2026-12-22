# <img src="https://images.mindcloud.co/apps/icons/i-nbox_1774379950545.png" alt="INBOX logo" width="28" height="28"> INBOX: Universal API

INBOX is an email marketing platform API for managing campaigns, newsletters, senders, contacts, contact lists, groups, custom fields, and segments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iNBOX/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://useinbox.com/
- **Vendor API docs:** https://reference.useinbox.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Campaigns](actions/get-all-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iNBOX/actions/get-all-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign With Custom HTML](actions/create-campaign-with-custom-html.md) | create | Creates a new INBOX campaign from custom HTML. |
| [Create Campaign With Newsletter](actions/create-campaign-with-newsletter.md) | create | Creates a new INBOX campaign from a newsletter. |
| [Get All Campaigns](actions/get-all-campaigns.md) | read | Retrieves all campaign records from INBOX. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves an existing campaign from INBOX. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Change Contact Status](actions/change-contact-status.md) | update | Updates a contact status in INBOX. |
| [Get All Contacts](actions/get-all-contacts.md) | read | Retrieves all contact records from INBOX. |
| [Get Contact](actions/get-contact.md) | read | Retrieves an existing contact from INBOX. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in INBOX. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Single Contact To List](actions/add-single-contact-to-list.md) | create | Adds a contact to an INBOX contact list. |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a new contact list in INBOX. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from INBOX. |
| [Delete Single Contact From List](actions/delete-single-contact-from-list.md) | delete | Removes a contact from an INBOX contact list. |
| [Get All Contact Lists](actions/get-all-contact-lists.md) | read | Retrieves all contact lists from INBOX. |
| [Replace Contact List](actions/replace-contact-list.md) | update | Replaces an existing contact list in INBOX. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in INBOX. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in INBOX. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes an existing custom field from INBOX. |
| [Get All Custom Fields](actions/get-all-custom-fields.md) | read | Retrieves all custom fields from INBOX. |
| [Replace Custom Field](actions/replace-custom-field.md) | update | Replaces an existing custom field in INBOX. |
| [Update Custom Field](actions/update-custom-field.md) | update | Updates an existing custom field in INBOX. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in INBOX. |
| [Delete Groups](actions/delete-groups.md) | delete | Deletes an existing group from INBOX. |
| [Get All Groups](actions/get-all-groups.md) | read | Retrieves all group records from INBOX. |
| [Replace Group](actions/replace-group.md) | update | Replaces an existing group in INBOX. |
| [Update Groups](actions/update-groups.md) | update | Updates an existing group in INBOX. |

### Import Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Import Status](actions/get-import-status.md) | read | Retrieves an import job status from INBOX. |
| [Import Contacts To List](actions/import-contacts-to-list.md) | create | Imports contacts into an INBOX contact list. |

### Newsletter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Newsletter](actions/create-newsletter.md) | create | Creates a new newsletter in INBOX. |
| [Delete Newsletter](actions/delete-newsletter.md) | delete | Deletes an existing newsletter from INBOX. |
| [Get All Newsletters](actions/get-all-newsletters.md) | read | Retrieves all newsletter records from INBOX. |
| [Get Newsletter](actions/get-newsletter.md) | read | Retrieves an existing newsletter from INBOX. |
| [Replace Newsletter](actions/replace-newsletter.md) | update | Replaces an existing newsletter in INBOX. |
| [Update Newsletter](actions/update-newsletter.md) | update | Updates an existing newsletter in INBOX. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from INBOX. |
| [Get All Segments](actions/get-all-segments.md) | read | Retrieves all segment records from INBOX. |

### Sender

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sender](actions/create-sender.md) | create | Creates a new sender in INBOX. |
| [Delete Sender](actions/delete-sender.md) | delete | Deletes an existing sender from INBOX. |
| [Get All Senders](actions/get-all-senders.md) | read | Retrieves all sender records from INBOX. |
| [Replace Sender](actions/replace-sender.md) | update | Replaces an existing sender in INBOX. |
| [Update Sender](actions/update-sender.md) | update | Updates an existing sender in INBOX. |

