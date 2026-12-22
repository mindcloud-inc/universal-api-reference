# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423589180.png" alt="Official Joke API logo" width="28" height="28"> Official Joke API: Universal API

Get random, typed, and identified jokes from the Official Joke API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/officialJokeAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://github.com/15Dkatz/official_joke_api
- **Vendor API docs:** https://github.com/15Dkatz/official_joke_api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Joke by ID](actions/get-joke-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officialJokeAPI/actions/get-joke-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (7)

### Joke

| Action | Operation | Description |
| --- | --- | --- |
| [Get Joke by ID](actions/get-joke-by-id.md) | read |  |
| [Get Random Joke](actions/get-random-joke.md) | read |  |
| [Get Random Joke by Type](actions/get-random-joke-by-type.md) | read |  |
| [Get Random Jokes](actions/get-random-jokes.md) | read |  |
| [Get Ten Jokes by Type](actions/get-ten-jokes-by-type.md) | read |  |
| [Get Ten Random Jokes](actions/get-ten-random-jokes.md) | read |  |

### Joke Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Joke Types](actions/list-joke-types.md) | read |  |

