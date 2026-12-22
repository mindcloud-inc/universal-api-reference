# <img src="https://images.mindcloud.co/apps/icons/sure-contact_1774883487922.png" alt="SureContact logo" width="28" height="28"> SureContact: Universal API

Manage contacts, campaigns, lists, and marketing automations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sureContact/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://surecontact.com
- **Vendor API docs:** https://api.surecontact.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sureContact/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Duplicate Campaign](actions/duplicate-campaign.md) | create | Creates a draft copy of a SureContact campaign. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a specific campaign from SureContact. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaign records from your SureContact account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from SureContact. |
| [Find Contact by Email](actions/find-contact-by-email.md) | read | Finds a contact in SureContact by email address. |
| [Find or Create Contact](actions/find-or-create-contact.md) | create | Finds a contact in SureContact, or creates one if no match is found. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a specific contact from SureContact. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves saved contact records from SureContact. |
| [List Contacts for List](actions/list-contacts-for-list.md) | read | Retrieves contacts in a specific SureContact list. |
| [List Contacts for Tag](actions/list-contacts-for-tag.md) | read | Retrieves contacts assigned to a SureContact tag. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in SureContact. |
| [Update Contact Status](actions/update-contact-status.md) | update | Updates a contact's status in SureContact. |
| [Upsert Contact](actions/upsert-contact.md) | update | Creates or updates a contact in SureContact by email. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts to List](actions/add-contacts-to-list.md) | update | Adds contacts to an existing SureContact list. |
| [Copy List](actions/copy-list.md) | create | Creates a copy of an existing SureContact list. |
| [Create List](actions/create-list.md) | create | Creates a new list in SureContact. |
| [Get List](actions/get-list.md) | read | Retrieves a specific list from SureContact. |
| [List Lists](actions/list-lists.md) | read | Retrieves available contact lists from SureContact. |
| [Remove Contacts from List](actions/remove-contacts-from-list.md) | update | Removes contacts from an existing SureContact list. |
| [Update List](actions/update-list.md) | update | Updates an existing list in SureContact. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note for a SureContact contact. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes for a SureContact contact. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in SureContact. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reports Overview](actions/get-reports-overview.md) | read | Retrieves high-level reporting metrics from SureContact. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts to Tag](actions/add-contacts-to-tag.md) | update | Adds contacts to an existing SureContact tag. |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in SureContact. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a specific tag from SureContact. |
| [List Tags](actions/list-tags.md) | read | Retrieves available contact tags from SureContact. |
| [Remove Contacts from Tag](actions/remove-contacts-from-tag.md) | update | Removes contacts from an existing SureContact tag. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in SureContact. |

