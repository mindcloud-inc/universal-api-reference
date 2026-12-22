# Affinda: Get specific resthook subscription

Retrieves a specific resthook subscription from Affinda.

```
POST https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Affinda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-webhook/run', {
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
| `id` | string | yes | Resthook subscription's ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "autoDeactivated": true,
      "autoDeactivateReason": "string",
      "event": "string",
      "id": 1,
      "organization": {},
      "targetUrl": "https://example.com",
      "version": "string",
      "workspace": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `autoDeactivated` | boolean |  |
| `autoDeactivateReason` | string |  |
| `event` | string |  |
| `id` | number |  |
| `organization` | object |  |
| `targetUrl` | string |  |
| `version` | string |  |
| `workspace` | object |  |

## Native endpoint

Through the native Affinda API, this operation is `GET /v3/resthook_subscriptions/:id` (base URL `https://api.us1.affinda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook.md) for the provider-specific parameters and requirements.

