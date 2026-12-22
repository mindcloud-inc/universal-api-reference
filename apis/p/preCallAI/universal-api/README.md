# <img src="https://images.mindcloud.co/apps/icons/apple-touch-icon-3_1775070156671.png" alt="PreCallAI logo" width="28" height="28"> PreCallAI: Universal API

PreCallAI helps teams build, manage, and run AI voice-call workflows with assistants, dialers, segments, campaigns, and call playground tooling.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/preCallAI/latest
- **Category:** Support / Contact Center
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://precallai.com
- **Vendor API docs:** https://docs.precallai.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assistants](actions/list-assistants.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/preCallAI/actions/list-assistants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Assistant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assistant](actions/create-assistant.md) | create | Creates a new assistant in PreCallAI. |
| [Delete Assistant](actions/delete-assistant.md) | delete | Deletes an existing assistant from PreCallAI. |
| [List Assistants](actions/list-assistants.md) | read | Retrieves assistants from PreCallAI. |
| [Update Assistant](actions/update-assistant.md) | update | Updates an existing assistant in PreCallAI. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in PreCallAI. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from PreCallAI. |

### Campaign Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Contacts](actions/list-campaign-contacts.md) | read | Retrieves campaign contacts from PreCallAI. |

### Dialer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dialer](actions/create-dialer.md) | create | Creates a new dialer in PreCallAI. |
| [Delete Dialer](actions/delete-dialer.md) | delete | Deletes an existing dialer from PreCallAI. |
| [List Dialers](actions/list-dialers.md) | read | Retrieves dialers from PreCallAI. |
| [Update Dialer](actions/update-dialer.md) | update | Updates an existing dialer in PreCallAI. |

### Playground Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Playground](actions/create-playground.md) | create | Creates a new playground in PreCallAI. |
| [List Playgrounds](actions/list-playgrounds.md) | read | Retrieves playground history from PreCallAI. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in PreCallAI. |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from PreCallAI. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from PreCallAI. |
| [Update Segment](actions/update-segment.md) | update | Updates an existing segment in PreCallAI. |

### Segment Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Upload Segment Contacts](actions/bulk-upload-segment-contacts.md) | create | Bulk uploads segment contacts in PreCallAI. |
| [Create Segment Contact](actions/create-segment-contact.md) | create | Creates a new segment contact in PreCallAI. |
| [Delete Segment Contact](actions/delete-segment-contact.md) | delete | Deletes an existing segment contact from PreCallAI. |
| [List Segment Contacts](actions/list-segment-contacts.md) | read | Retrieves segment contacts from PreCallAI. |
| [Update Segment Contact](actions/update-segment-contact.md) | update | Updates an existing segment contact in PreCallAI. |

