# Official Joke API: Get Random Joke by Type



```
POST https://connect.mindcloud.co/v2/universal/apps/officialJokeAPI/actions/get-random-joke-by-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Official Joke API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officialJokeAPI/actions/get-random-joke-by-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officialJokeAPI/actions/get-random-joke-by-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes | Joke type returned by List Joke Types. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "punchline": "string",
      "setup": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Provider joke identifier. |
| `punchline` | string | Joke punchline. |
| `setup` | string | Joke setup. |
| `type` | string | Provider joke type. |

## Native endpoint

Through the native Official Joke API API, this operation is `GET /jokes/:type/random` (base URL `https://official-joke-api.appspot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-joke-by-type.md) for the provider-specific parameters and requirements.

