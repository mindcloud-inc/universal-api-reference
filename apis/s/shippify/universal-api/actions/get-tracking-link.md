# Shippify: Get Tracking Link

Retrieves a secure delivery tracking link from Shippify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-tracking-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shippify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-tracking-link/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-tracking-link/run', {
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
| `id` | string | yes | Shippify delivery identifier or reference ID to retrieve the tracking link for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "recipient": {
        "email": "ava@example.com",
        "name": "Ava Chen"
      },
      "token": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `recipient.email` | string | Recipient email. |
| `recipient.name` | string | Recipient name. |
| `token` | string | Tracking token. |
| `url` | string | Tracking URL. |

## Native endpoint

Through the native Shippify API, this operation is `GET /v1/deliveries/token/:id` (base URL `https://api.shippify.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracking-link.md) for the provider-specific parameters and requirements.

