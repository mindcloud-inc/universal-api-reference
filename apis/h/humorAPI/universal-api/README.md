# <img src="https://images.mindcloud.co/apps/icons/humor-api_1771598100157.png" alt="Humor API logo" width="28" height="28"> Humor API: Universal API

Search jokes, memes, gifs, puns, and playful text content.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/humorAPI/latest
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://humorapi.com
- **Vendor API docs:** https://humorapi.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Joke](actions/get-random-joke.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/get-random-joke/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Gif

| Action | Operation | Description |
| --- | --- | --- |
| [Search Gifs](actions/search-gifs.md) | read |  |

### Joke

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Joke](actions/analyze-joke.md) | read |  |
| [Create Joke](actions/create-joke.md) | create |  |
| [Downvote Joke](actions/downvote-joke.md) | update |  |
| [Get Random Joke](actions/get-random-joke.md) | read |  |
| [Search Jokes](actions/search-jokes.md) | read |  |
| [Submit Joke](actions/submit-joke.md) | create |  |
| [Upvote Joke](actions/upvote-joke.md) | update |  |

### Meme

| Action | Operation | Description |
| --- | --- | --- |
| [Downvote Meme](actions/downvote-meme.md) | update |  |
| [Get Random Meme](actions/get-random-meme.md) | read |  |
| [Search Memes](actions/search-memes.md) | read |  |
| [Upvote Meme](actions/upvote-meme.md) | update |  |

### Text

| Action | Operation | Description |
| --- | --- | --- |
| [Insult](actions/insult.md) | read |  |
| [Praise](actions/praise.md) | read |  |

### Word

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Nonsense Word](actions/generate-nonsense-word.md) | read |  |

### Wordrating

| Action | Operation | Description |
| --- | --- | --- |
| [Rate Word](actions/rate-word.md) | read |  |

