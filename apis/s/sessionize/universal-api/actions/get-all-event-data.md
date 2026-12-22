# Sessionize: Get All Event Data

Retrieves all event data from Sessionize.

```
POST https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/get-all-event-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sessionize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/get-all-event-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endpointId": "jl4ktls0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/get-all-event-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endpointId": "jl4ktls0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endpointId` | string | yes | Sessionize event API endpoint ID from URLs like https://sessionize.com/api/v2/{endpointId}/view/All. Default: `jl4ktls0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categories": [
        {}
      ],
      "questions": [
        {}
      ],
      "rooms": [
        {}
      ],
      "sessions": [
        {}
      ],
      "speakers": [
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
| `categories` | array<object> | Session and speaker categories. |
| `questions` | array<object> | Custom questions configured for the endpoint. |
| `rooms` | array<object> | Event rooms. |
| `sessions` | array<object> | Event sessions returned by the endpoint. |
| `speakers` | array<object> | Event speakers returned by the endpoint. |

## Native endpoint

Through the native Sessionize API, this operation is `GET /api/v2/:endpointId/view/All` (base URL `https://sessionize.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-event-data.md) for the provider-specific parameters and requirements.

