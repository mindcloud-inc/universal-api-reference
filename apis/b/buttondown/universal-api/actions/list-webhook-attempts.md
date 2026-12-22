# Buttondown: List Webhook Attempts

Retrieves webhook attempts from Buttondown.

```
POST https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/list-webhook-attempts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Buttondown `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/list-webhook-attempts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/list-webhook-attempts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Webhook ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "next": "string",
      "previous": "string",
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
| `count` | number | Total number of matching webhook attempts returned by Buttondown. |
| `next` | string | Pagination URL for the next page when Buttondown provides one. |
| `previous` | string | Pagination URL for the previous page when Buttondown provides one. |
| `results` | array<object> | Webhook delivery attempts returned by Buttondown for the selected webhook. |

## Native endpoint

Through the native Buttondown API, this operation is `GET /webhooks/:id/attempts` (base URL `https://api.buttondown.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhook-attempts.md) for the provider-specific parameters and requirements.

