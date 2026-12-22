# <img src="https://images.mindcloud.co/apps/icons/randomdog_1785420642511.png" alt="random.dog logo" width="28" height="28"> random.dog: Universal API

Retrieve a random dog media URL, optionally including or excluding file extensions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/randomdog/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://random.dog/
- **Vendor API docs:** https://github.com/AdenFlorian/random.dog

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Dog Media](actions/get-random-dog-media.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomdog/actions/get-random-dog-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Dog Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Dog Media](actions/get-random-dog-media.md) | read |  |

