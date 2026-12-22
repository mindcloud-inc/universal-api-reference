# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-18-at-16_1773863041812.png" alt="DealMachine logo" width="28" height="28"> DealMachine: Universal API

Manage real estate leads, lists, tags, notes, and mail sequences

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dealMachine/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dealmachine.com
- **Vendor API docs:** https://docs.dealmachine.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lead Statuses](actions/list-lead-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dealMachine/actions/list-lead-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead](actions/add-lead.md) | create |  |
| [Add Lead To Lists](actions/add-lead-to-lists.md) | update |  |
| [Add Tags To Lead](actions/add-tags-to-lead.md) | update |  |
| [Assign Team Member To Lead](actions/assign-team-member-to-lead.md) | update |  |
| [Delete Lead](actions/delete-lead.md) | delete |  |
| [End Lead Mail Sequence](actions/end-lead-mail-sequence.md) | update |  |
| [Get Lead](actions/get-lead.md) | read |  |
| [List Leads](actions/list-leads.md) | read |  |
| [Pause Lead Mail Sequence](actions/pause-lead-mail-sequence.md) | update |  |
| [Remove Lead From Lists](actions/remove-lead-from-lists.md) | update |  |
| [Remove Tags From Lead](actions/remove-tags-from-lead.md) | update |  |
| [Start Lead Mail Sequence](actions/start-lead-mail-sequence.md) | update |  |
| [Update Lead Custom Field](actions/update-lead-custom-field.md) | update |  |
| [Update Lead Status](actions/update-lead-status.md) | update |  |

### Lead Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Note](actions/create-lead-note.md) | create |  |

### Lead Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Statuses](actions/list-lead-statuses.md) | read |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists](actions/list-lists.md) | read |  |

### Mail Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [List Mail Sequences](actions/list-mail-sequences.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read |  |

