# Freepik: Search Sound Effects



```
POST https://connect.mindcloud.co/v2/universal/apps/freepik/actions/search-sound-effects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freepik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freepik/actions/search-sound-effects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freepik/actions/search-sound-effects/run', {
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
| `q` | string | no | Sound effect search query. Default: `click`. |
| `limit` | number | no | Maximum number of sound effects to return. Default: `1`. |
| `offset` | number | no | Zero-based sound effect result offset. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Total matching sound effects. |
| `results` | array<object> | Matching sound effects. |

## Native endpoint

Through the native Freepik API, this operation is `GET /v1/sound-effects` (base URL `https://api.freepik.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-sound-effects.md) for the provider-specific parameters and requirements.

