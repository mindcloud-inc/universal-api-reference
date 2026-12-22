# <img src="https://images.mindcloud.co/apps/icons/nimble_1773958238822.png" alt="Nimble logo" width="28" height="28"> Nimble: Universal API

Manage Nimble contacts, leads, deals, pipelines, notes, and draft messages.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nimble/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nimble.com/
- **Vendor API docs:** https://www.nimble.com/developers/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nimble/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Proceedings](actions/list-contact-proceedings.md) | read | Retrieves proceedings for a contact from Nimble. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Tags to Contact](actions/assign-tags-to-contact.md) | update | Updates tags for a contact in Nimble. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Nimble. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Nimble. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Nimble by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a filtered list of contacts from Nimble. |
| [Search Contacts by Identifiers](actions/search-contacts-by-identifiers.md) | read |  |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Nimble. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Nimble. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from Nimble. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from Nimble by ID. |
| [List Deals](actions/list-deals.md) | read | Retrieves a list of deals from Nimble. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Nimble. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Exit Lead from Pipeline Successfully](actions/exit-lead-from-pipeline-successfully.md) | update | Marks a lead as successfully exited from a Nimble pipeline. |
| [Exit Lead from Pipeline Unsuccessfully](actions/exit-lead-from-pipeline-unsuccessfully.md) | update | Marks a lead as unsuccessfully exited from a Nimble pipeline. |
| [Move Lead To Pipeline Stage](actions/move-lead-to-pipeline-stage.md) | update | Moves a lead to a pipeline stage in Nimble. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Message](actions/create-draft-message.md) | create | Creates a draft message in Nimble. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Note](actions/create-contact-note.md) | create | Creates a note for one or more Nimble contacts. |
| [Delete Contact Note](actions/delete-contact-note.md) | delete | Deletes an existing contact note from Nimble. |
| [List Contact Notes](actions/list-contact-notes.md) | read | Retrieves notes for a contact from Nimble. |
| [Update Contact Note](actions/update-contact-note.md) | update | Updates an existing note for Nimble contacts. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Pipelines](actions/list-contact-pipelines.md) | read | Retrieves available contact pipelines from Nimble. |
| [List Deal Pipelines](actions/list-deal-pipelines.md) | read | Retrieves available deal pipelines from Nimble. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from Nimble. |

