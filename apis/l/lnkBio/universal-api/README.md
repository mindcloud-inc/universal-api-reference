# <img src="https://images.mindcloud.co/apps/icons/lnk-bio_1774529800984.png" alt="Lnk.Bio logo" width="28" height="28"> Lnk.Bio: Universal API

Manage your Lnk.Bio profile, Lnks, and groups through the official Lnk.Bio API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lnkBio/latest
- **Category:** Marketing
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lnk.bio/
- **Vendor API docs:** https://api.lnk.bio/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Basic Profile Info](actions/retrieve-basic-profile-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lnkBio/actions/retrieve-basic-profile-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Lnk Groups](actions/list-lnk-groups.md) | read | Retrieves Lnk groups from Lnk.Bio. |

### Lnk

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lnk](actions/create-lnk.md) | create | Creates a new Lnk in Lnk.Bio. |
| [Delete Lnk](actions/delete-lnk.md) | delete | Deletes an existing Lnk from Lnk.Bio. |
| [List Lnks](actions/list-lnks.md) | read | Retrieves current Lnks from Lnk.Bio. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Basic Profile Info](actions/retrieve-basic-profile-info.md) | read | Retrieves the authenticated user's profile from Lnk.Bio. |

