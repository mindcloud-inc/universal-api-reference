# Recommand: Get Playground

Retrieves the current playground from Recommand.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-playground/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-playground/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-playground/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "playground": {
        "createdAt": "string",
        "id": "string",
        "isPlayground": true,
        "name": "Ava Chen",
        "teamDescription": "string",
        "updatedAt": "string",
        "useTestNetwork": true
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `playground` | object |  |
| `playground.createdAt` | string |  |
| `playground.id` | string |  |
| `playground.isPlayground` | boolean |  |
| `playground.name` | string |  |
| `playground.teamDescription` | string |  |
| `playground.updatedAt` | string |  |
| `playground.useTestNetwork` | boolean |  |
| `success` | boolean |  |

## Native endpoint

Through the native Recommand API, this operation is `GET /api/v1/playgrounds/current` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-playground.md) for the provider-specific parameters and requirements.

