# Prembly: Get Verification Status

Retrieves a verification status from Prembly.

```
POST https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-verification-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prembly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-verification-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-verification-status/run', {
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
      "billing_status": true,
      "created_at": "2026-05-07T12:00:00.000Z",
      "endpoint_name": "Ava Chen",
      "endpoint": {
        "code": "string",
        "id": "string",
        "name": "Ava Chen"
      },
      "organisation": "string",
      "organisation_name": "Ava Chen",
      "price": "string",
      "product": "string",
      "reference": "string",
      "request_data": "string",
      "response_code": "string",
      "response_data": "string",
      "source": "string",
      "verification_status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billing_status` | boolean |  |
| `created_at` | date |  |
| `endpoint_name` | string |  |
| `endpoint.code` | string |  |
| `endpoint.id` | string |  |
| `endpoint.name` | string |  |
| `organisation` | string |  |
| `organisation_name` | string |  |
| `price` | string |  |
| `product` | string |  |
| `reference` | string |  |
| `request_data` | string |  |
| `response_code` | string |  |
| `response_data` | string |  |
| `source` | string |  |
| `verification_status` | string |  |

## Native endpoint

Through the native Prembly API, this operation is `GET /verification/:id/status` (base URL `https://api.prembly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-verification-status.md) for the provider-specific parameters and requirements.

