# <img src="https://images.mindcloud.co/apps/icons/random-user_1785420756054.png" alt="Random User logo" width="28" height="28"> Random User: Universal API

Generate synthetic user profiles for application testing

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/randomUser/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://randomuser.me/
- **Vendor API docs:** https://randomuser.me/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Random Users](actions/generate-random-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomUser/actions/generate-random-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Random Users](actions/generate-random-users.md) | read |  |

