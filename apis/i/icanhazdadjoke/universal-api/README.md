# <img src="https://images.mindcloud.co/apps/icons/icanhazdadjoke_1785420699150.png" alt="icanhazdadjoke logo" width="28" height="28"> icanhazdadjoke: Universal API

Fetch random dad jokes, retrieve jokes by ID, and search the icanhazdadjoke catalog.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/icanhazdadjoke/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://icanhazdadjoke.com
- **Vendor API docs:** https://icanhazdadjoke.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Dad Joke](actions/fetch-dad-joke.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/icanhazdadjoke/actions/fetch-dad-joke/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jokeId": "string"
  }
}'
```

## Actions (4)

### Joke

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Dad Joke](actions/fetch-dad-joke.md) | read | Retrieves a specific dad joke from icanhazdadjoke. |
| [Fetch Random Dad Joke](actions/fetch-random-dad-joke.md) | read | Retrieves a random dad joke from icanhazdadjoke. |
| [Search Dad Jokes](actions/search-dad-jokes.md) | read | Finds dad jokes in icanhazdadjoke by search term. |

### Slack Dad Joke

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Random Slack Dad Joke](actions/fetch-random-slack-dad-joke.md) | read | Retrieves a random dad joke from icanhazdadjoke formatted for Slack. |

