# MoreApp: Retrieve Webhook Subscriber

Retrieves a webhook subscriber from MoreApp.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/retrieve-webhook-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoreApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/retrieve-webhook-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "209321",
    "subscriberId": "69bc494c924bd75a32934747"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/retrieve-webhook-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "209321",
      "subscriberId": "69bc494c924bd75a32934747"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | MoreApp customer identifier. Default: `209321`. |
| `subscriberId` | string | yes | MoreApp subscriber identifier. Default: `69bc494c924bd75a32934747`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "secret": "string",
      "status": "string",
      "type": [
        "string"
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `name` | string |  |
| `secret` | string |  |
| `status` | string |  |
| `type` | array<string> |  |
| `url` | string |  |

## Native endpoint

Through the native MoreApp API, this operation is `GET /api/v1.0/webhooks/customer/{{customerId}}/subscribers/{{subscriberId}}` (base URL `https://api.moreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-webhook-subscriber.md) for the provider-specific parameters and requirements.

