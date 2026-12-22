# <img src="https://images.mindcloud.co/apps/icons/spoki_1773782693060.png" alt="Spoki logo" width="28" height="28"> Spoki: Universal API

Spoki: Manage WhatsApp contacts, campaigns, automations, and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/spoki/latest
- **Category:** Communication / Team Messaging
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.spoki.com/
- **Vendor API docs:** https://documenter.getpostman.com/view/21611004/UzBqnPvF

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Automation](actions/create-automation.md) | create | Creates an automation with steps, triggers, and optional automation groups. |
| [List Automations](actions/list-automations.md) | read | Lists and searches automations for the authenticated account. |
| [Retrieve Automation](actions/retrieve-automation.md) | read | Retrieves an automation by ID. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a campaign from an existing automation or template. |
| [List Campaigns](actions/list-campaigns.md) | read | Lists campaigns for the authenticated account, including status and delivery metrics. |
| [Retrieve Campaign](actions/retrieve-campaign.md) | read | Retrieves a campaign by ID. |
| [Update Campaign](actions/update-campaign.md) | update | Updates a campaign by ID, including scheduling, status, or list settings. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact by ID. |
| [List Contacts](actions/list-contacts.md) | read | Lists and searches contacts for the authenticated account. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact by ID. |
| [Sync Contacts](actions/sync-contacts.md) | create | Creates a contact or updates an existing one using the provided contact data. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact by ID. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new contact list. |
| [List Lists](actions/list-lists.md) | read | Lists and searches contact lists for the authenticated account. |
| [Retrieve List](actions/retrieve-list.md) | read | Retrieves a contact list by ID. |
| [Sync List Contacts](actions/sync-list-contacts.md) | update | Creates or updates up to 500 contacts and adds them to the selected list. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a WhatsApp template for the authenticated account or a specific active WhatsApp channel. |
| [List Templates](actions/list-templates.md) | read | Lists templates for the authenticated account, with optional filtering by channel-specific WABA. |
| [Retrieve Template](actions/retrieve-template.md) | read | Retrieves a template by ID, with optional channel scoping for multi-WABA accounts. |
| [Update Template](actions/update-template.md) | update | Updates an existing WhatsApp template by ID with partial changes. |

