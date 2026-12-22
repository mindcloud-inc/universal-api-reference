# <img src="https://images.mindcloud.co/apps/icons/ice-cubes_1774871340639.png" alt="IceCubes logo" width="28" height="28"> IceCubes: Universal API

Access meetings, transcripts, action items, contacts, and insights

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iceCubes/latest
- **Category:** Communication / Video Communications
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://icecubes.app
- **Vendor API docs:** https://icecubes.app/docs/api/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Action Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action Item](actions/create-action-item.md) | create |  |
| [List Action Items](actions/list-action-items.md) | read |  |
| [Update Action Item](actions/update-action-item.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read |  |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting](actions/get-meeting.md) | read |  |
| [Get Meeting Insights](actions/get-meeting-insights.md) | read |  |
| [Get Meeting Notes](actions/get-meeting-notes.md) | read |  |
| [Get Meeting Transcript](actions/get-meeting-transcript.md) | read |  |
| [List Meetings](actions/list-meetings.md) | read |  |
| [Search Meeting Content](actions/search-meeting-content.md) | read |  |
| [Update Meeting Notes](actions/update-meeting-notes.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |

