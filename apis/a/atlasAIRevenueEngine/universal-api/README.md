# <img src="https://images.mindcloud.co/apps/icons/atlas-airevenue-engine_1773946182468.png" alt="Atlas AI Revenue Engine logo" width="28" height="28"> Atlas AI Revenue Engine: Universal API

Manage Atlas campaigns, calls, bookings, and knowledge files

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/atlasAIRevenueEngine/latest
- **Category:** Support / Contact Center
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://youratlas.com
- **Vendor API docs:** https://apidocs.youratlas.com/what-can-you-build-with-the-atlas-api-2063751m0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atlasAIRevenueEngine/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Bookings](actions/list-call-bookings.md) | read |  |
| [List Campaign Bookings](actions/list-campaign-bookings.md) | read |  |

### Call Record

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Call Record](actions/delete-call-record.md) | delete |  |
| [Get Call Record](actions/get-call-record.md) | read |  |
| [List Call Records](actions/list-call-records.md) | read |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Campaign](actions/delete-campaign.md) | delete |  |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [List Knowledge Base File Linked Campaigns](actions/list-knowledge-base-file-linked-campaigns.md) | read |  |
| [Set Campaign Status](actions/set-campaign-status.md) | update |  |
| [Update Campaign](actions/update-campaign.md) | update |  |

### Knowledge Base File

| Action | Operation | Description |
| --- | --- | --- |
| [Add Knowledge Base File to Collection](actions/add-knowledge-base-file-to-collection.md) | create |  |
| [Attach Knowledge Base File to Campaign](actions/attach-knowledge-base-file-to-campaign.md) | create |  |
| [Delete Knowledge Base File](actions/delete-knowledge-base-file.md) | delete |  |
| [Detach Knowledge Base File from Campaign](actions/detach-knowledge-base-file-from-campaign.md) | delete |  |
| [List Campaign Knowledge Base Files](actions/list-campaign-knowledge-base-files.md) | read |  |
| [List Knowledge Base Files](actions/list-knowledge-base-files.md) | read |  |
| [Remove Knowledge Base File from Collection](actions/remove-knowledge-base-file-from-collection.md) | delete |  |
| [Upload Knowledge Base File](actions/upload-knowledge-base-file.md) | create |  |
| [Upload Knowledge from URL](actions/upload-knowledge-from-url.md) | create |  |

### Scheduled Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scheduled Call](actions/create-scheduled-call.md) | create |  |
| [List Scheduled Calls](actions/list-scheduled-calls.md) | read |  |

### Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Statistics](actions/get-campaign-statistics.md) | read |  |
| [List Campaign Overview Statistics](actions/list-campaign-overview-statistics.md) | read |  |

