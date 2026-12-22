# RandomFox: Get Random Foxes



```
POST https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-foxes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RandomFox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-foxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "count": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-foxes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "count": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | number | yes | Number of unique foxes to return (1–20). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "images": [
        "string"
      ],
      "links": [
        "https://example.com"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `images` | array<string> | Direct URLs of the returned random fox images. |
| `links` | array<string> | RandomFox page URLs corresponding to the returned images. |

## Native endpoint

Through the native RandomFox API, this operation is `GET /api/v1/getfoxes/` (base URL `https://randomfox.ca`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-foxes.md) for the provider-specific parameters and requirements.

