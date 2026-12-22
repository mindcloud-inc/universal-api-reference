# <img src="https://images.mindcloud.co/apps/icons/hack-md_1774985286316.png" alt="HackMD logo" width="28" height="28"> HackMD: Universal API

HackMD is a collaborative markdown note-taking and documentation platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hackMD/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hackmd.io
- **Vendor API docs:** https://api.hackmd.io/v1/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hackMD/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [Delete Note](actions/delete-note.md) | delete |  |
| [Get Note](actions/get-note.md) | read |  |
| [List Note History](actions/list-note-history.md) | read |  |
| [List Notes](actions/list-notes.md) | read |  |
| [Update Note](actions/update-note.md) | update |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

