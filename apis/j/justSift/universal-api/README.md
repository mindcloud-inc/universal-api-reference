# <img src="https://images.mindcloud.co/apps/icons/just-sift-icon_1776796080342.png" alt="JustSift logo" width="28" height="28"> JustSift: Universal API

Access Sift people directory profiles, search, media, and field metadata through the official JustSift API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/justSift/latest
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.justsift.com
- **Vendor API docs:** https://developers.justsift.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Person Fields](actions/list-person-fields.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/justSift/actions/list-person-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Fields](actions/list-person-fields.md) | read |  |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person Media](actions/get-person-media.md) | read |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Advanced People Search](actions/advanced-people-search.md) | read |  |
| [Get Person](actions/get-person.md) | read |  |
| [Search People](actions/search-people.md) | read |  |

