# icanhazdadjoke: Fetch Dad Joke

Retrieves a specific dad joke from icanhazdadjoke.

```
POST https://connect.mindcloud.co/v2/universal/apps/icanhazdadjoke/actions/fetch-dad-joke/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a icanhazdadjoke `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/icanhazdadjoke/actions/fetch-dad-joke/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jokeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jokeId` | string | yes | ID of the dad joke to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "joke": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Dad joke ID. |
| `joke` | string | Dad joke text. |
| `status` | number | HTTP-style status from the API response. |

## Native endpoint

Through the native icanhazdadjoke API, this operation is `GET /j/:jokeId` (base URL `https://icanhazdadjoke.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-dad-joke.md) for the provider-specific parameters and requirements.

