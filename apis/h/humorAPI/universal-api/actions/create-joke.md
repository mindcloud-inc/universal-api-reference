# Humor API: Create Joke



```
POST https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/create-joke/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Humor API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/create-joke/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/create-joke/run', {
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
| `topics` | string | no | Comma-separated topics the generated joke should be about. |
| `maxLength` | number | no | Maximum joke length in letters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "joke": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `joke` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Humor API API, this operation is `GET /jokes/create` (base URL `https://api.humorapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-joke.md) for the provider-specific parameters and requirements.

