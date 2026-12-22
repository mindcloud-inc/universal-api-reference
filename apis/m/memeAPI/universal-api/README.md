# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423597736.png" alt="Meme API logo" width="28" height="28"> Meme API: Universal API

Meme API through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/memeAPI/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Memes From Subreddit](actions/fetch-memes-from-subreddit.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-memes-from-subreddit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subreddit": "string",
    "count": 1
  }
}'
```

## Actions (4)

### Meme

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Random Meme](actions/fetch-random-meme.md) | read |  |
| [Fetch Random Meme From Subreddit](actions/fetch-random-meme-from-subreddit.md) | read |  |

### Meme Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Memes From Subreddit](actions/fetch-memes-from-subreddit.md) | read |  |
| [Fetch Random Memes](actions/fetch-random-memes.md) | read |  |

