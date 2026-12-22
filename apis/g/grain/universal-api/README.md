# <img src="https://images.mindcloud.co/apps/icons/grain_1772219699662.png" alt="Grain logo" width="28" height="28"> Grain: Universal API

Record meetings, share highlights, summarize calls, and coach teams.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/grain/latest
- **Category:** Communication / Video Communications
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://grain.com
- **Vendor API docs:** https://developers.grain.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grain/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Hook](actions/create-hook.md) | create | Creates a new hook in Grain. |
| [Delete Hook](actions/delete-hook.md) | delete | Deletes a hook from Grain. |
| [List Hooks](actions/list-hooks.md) | read | Retrieves hooks from Grain. |

### Meeting Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Meeting Types](actions/list-meeting-types.md) | read | Retrieves meeting types from Grain. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag to Recording](actions/add-tag-to-recording.md) | update | Adds a tag to a recording in Grain. |
| [Download Recording](actions/download-recording.md) | read | Downloads a recording from Grain. |
| [Get Recording](actions/get-recording.md) | read | Retrieves a recording from Grain. |
| [Get Recording Transcript JSON](actions/get-recording-transcript-json.md) | read | Retrieves a recording transcript in JSON from Grain. |
| [Get Recording Transcript SRT](actions/get-recording-transcript-srt.md) | read | Retrieves a recording transcript in SRT from Grain. |
| [Get Recording Transcript TXT](actions/get-recording-transcript-txt.md) | read | Retrieves a recording transcript in TXT from Grain. |
| [Get Recording Transcript VTT](actions/get-recording-transcript-vtt.md) | read | Retrieves a recording transcript in VTT from Grain. |
| [List Recordings](actions/list-recordings.md) | read | Retrieves recordings from Grain. |
| [Remove Tag from Recording](actions/remove-tag-from-recording.md) | delete | Removes a tag from a recording in Grain. |
| [Share Recording to Team](actions/share-recording-to-team.md) | update | Shares a recording with a team in Grain. |
| [Share Recording to User](actions/share-recording-to-user.md) | update | Shares a recording with a user in Grain. |
| [Unshare Recording from Team](actions/unshare-recording-from-team.md) | delete | Unshares a recording from a team in Grain. |
| [Unshare Recording from User](actions/unshare-recording-from-user.md) | delete | Unshares a recording from a user in Grain. |
| [Update Recording](actions/update-recording.md) | update | Updates an existing recording in Grain. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves workspace teams from Grain. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves workspace users from Grain. |

