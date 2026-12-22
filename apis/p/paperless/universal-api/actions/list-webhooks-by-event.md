# Paperless: List Webhooks By Event



```
POST https://connect.mindcloud.co/v2/universal/apps/paperless/actions/list-webhooks-by-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperless/actions/list-webhooks-by-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event": "string",
    "oauthApplicationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperless/actions/list-webhooks-by-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event": "string",
      "oauthApplicationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event` | string | yes | The Paperless webhook event to filter by. |
| `oauthApplicationId` | number | yes | The Paperless integration or OAuth application ID for webhook subscriptions. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": [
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
| `count` | number |  |
| `data` | array<object> |  |

## Native endpoint

Through the native Paperless API, this operation is `GET /webhooks` (base URL `https://app.paperless.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks-by-event.md) for the provider-specific parameters and requirements.

