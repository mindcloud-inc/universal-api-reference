# <img src="https://images.mindcloud.co/apps/icons/t-opdesk_1775165856397.png" alt="TOPdesk logo" width="28" height="28"> TOPdesk: Universal API

Manage service tickets, assets, and self-service workflows in TOPdesk.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tOPdesk/latest
- **Category:** Support / Ticketing
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.topdesk.com
- **Vendor API docs:** https://developers.topdesk.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Incident Statuses](actions/list-incident-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tOPdesk/actions/list-incident-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Add Incident Time Spent](actions/add-incident-time-spent.md) | create | Creates a time spent entry for an incident in TOPdesk. |
| [Archive Incident by ID](actions/archive-incident-by-id.md) | update | Archives an incident in TOPdesk by ID. |
| [Create Incident](actions/create-incident.md) | create | Creates a new incident in TOPdesk. |
| [Deescalate Incident by ID](actions/deescalate-incident-by-id.md) | update | Deescalates an incident in TOPdesk by ID. |
| [Escalate Incident by ID](actions/escalate-incident-by-id.md) | update | Escalates an incident in TOPdesk by ID. |
| [Get Incident by ID](actions/get-incident-by-id.md) | read | Retrieves an incident from TOPdesk by ID. |
| [Get Incident by Number](actions/get-incident-by-number.md) | read | Retrieves an incident from TOPdesk by number. |
| [Get Incident Progress Trail Count](actions/get-incident-progress-trail-count.md) | read | Retrieves an incident progress trail count from TOPdesk. |
| [Get Incident Time Spent](actions/get-incident-time-spent.md) | read | Retrieves time spent for an incident from TOPdesk. |
| [List Deescalation Reasons](actions/list-deescalation-reasons.md) | read | Retrieves incident deescalation reasons from TOPdesk. |
| [List Escalation Reasons](actions/list-escalation-reasons.md) | read | Retrieves incident escalation reasons from TOPdesk. |
| [List Incident Actions](actions/list-incident-actions.md) | read | Retrieves actions for an incident from TOPdesk. |
| [List Incident Call Types](actions/list-incident-call-types.md) | read | Retrieves incident call types from TOPdesk. |
| [List Incident Categories](actions/list-incident-categories.md) | read | Retrieves incident categories from TOPdesk. |
| [List Incident Priorities](actions/list-incident-priorities.md) | read | Retrieves available incident priorities from TOPdesk. |
| [List Incident Progress Trail](actions/list-incident-progress-trail.md) | read | Retrieves the progress trail for an incident from TOPdesk. |
| [List Incident Requests](actions/list-incident-requests.md) | read | Retrieves requests for an incident from TOPdesk. |
| [List Incident Statuses](actions/list-incident-statuses.md) | read | Retrieves available incident statuses from TOPdesk. |
| [List Incident Subcategories](actions/list-incident-subcategories.md) | read | Retrieves incident subcategories from TOPdesk. |
| [List Incident Urgencies](actions/list-incident-urgencies.md) | read | Retrieves available incident urgencies from TOPdesk. |
| [List Incidents](actions/list-incidents.md) | read | Retrieves a list of incidents from TOPdesk. |
| [Replace Incident by ID](actions/replace-incident-by-id.md) | update | Replaces an existing incident in TOPdesk by ID. |
| [Replace Incident by Number](actions/replace-incident-by-number.md) | update | Replaces an existing incident in TOPdesk by number. |
| [Unarchive Incident by ID](actions/unarchive-incident-by-id.md) | update | Unarchives an incident in TOPdesk by ID. |
| [Update Incident by ID (Patch)](actions/update-incident-by-id-patch.md) | update | Updates an incident in TOPdesk by ID. |
| [Update Incident by Number (Patch)](actions/update-incident-by-number-patch.md) | update | Updates an incident in TOPdesk by number. |

