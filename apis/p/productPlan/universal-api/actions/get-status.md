# ProductPlan: Get Status

Retrieves application status details from ProductPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProductPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-status/run', {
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
      "application": "string",
      "generated_at": "2026-05-07T12:00:00.000Z",
      "status": {},
      "user": {},
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `application` | string | API name reported by the ProductPlan status endpoint. |
| `generated_at` | date | Timestamp when the status payload was generated. |
| `status` | object | Nested health information for ProductPlan services. |
| `user` | object | Authenticated ProductPlan user information returned by the status endpoint. |
| `version` | number | API version reported by the ProductPlan status endpoint. |

## Native endpoint

Through the native ProductPlan API, this operation is `GET /status` (base URL `https://app.productplan.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-status.md) for the provider-specific parameters and requirements.

