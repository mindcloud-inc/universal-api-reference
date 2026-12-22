# Sendcrux: Get Email List

Retrieves an email list from Sendcrux by UID.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/get-email-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendcrux `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/get-email-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/get-email-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | The unique identifier of the list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {},
      "list": {},
      "statistics": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact` | object |  |
| `list` | object |  |
| `statistics` | object |  |

## Native endpoint

Through the native Sendcrux API, this operation is `GET /api/v1/lists/:uid` (base URL `https://sendcrux.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-list.md) for the provider-specific parameters and requirements.

