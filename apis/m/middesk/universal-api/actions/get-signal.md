# Middesk: Retrieve a signal

Retrieves a signal from your Middesk account.

```
POST https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-signal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Middesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-signal/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-signal/run', {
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
| `id` | string | yes | ID of the signal to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        "string"
      ],
      "batchId": "string",
      "businessId": "string",
      "createdAt": "string",
      "externalId": "string",
      "id": "string",
      "modelSlug": "string",
      "name": "Ava Chen",
      "object": "string",
      "people": [
        "string"
      ],
      "reasons": [
        {}
      ],
      "requester": {},
      "score": 1,
      "tin": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses` | array<string> |  |
| `batchId` | string |  |
| `businessId` | string |  |
| `createdAt` | string |  |
| `externalId` | string |  |
| `id` | string |  |
| `modelSlug` | string |  |
| `name` | string |  |
| `object` | string |  |
| `people` | array<string> |  |
| `reasons` | array<object> |  |
| `requester` | object |  |
| `score` | number |  |
| `tin` | string |  |

## Native endpoint

Through the native Middesk API, this operation is `GET /signals/:id` (base URL `https://api.middesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signal.md) for the provider-specific parameters and requirements.

