# Humor API: Get Random Joke



```
POST https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/get-random-joke/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Humor API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/get-random-joke/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/get-random-joke/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeTags` | string | no | Comma-separated tags the joke should include. |
| `excludeTags` | string | no | Comma-separated tags the joke must not include. |
| `minRating` | number | no | Minimum rating between 0 and 10. |
| `maxLength` | number | no | Maximum joke length in letters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "joke": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `joke` | string |  |

## Native endpoint

Through the native Humor API API, this operation is `GET /jokes/random` (base URL `https://api.humorapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-joke.md) for the provider-specific parameters and requirements.

