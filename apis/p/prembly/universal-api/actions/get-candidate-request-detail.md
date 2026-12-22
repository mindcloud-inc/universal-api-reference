# Prembly: Get Candidate Request Detail

Retrieves a candidate request from Prembly.

```
POST https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-candidate-request-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prembly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-candidate-request-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-candidate-request-detail/run', {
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
      "candidate_email": "ava@example.com",
      "candidate_name": "Ava Chen",
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "package": {
        "id": "string",
        "name": "Ava Chen"
      },
      "payment_status": "string",
      "reference": "string",
      "response_submitted": true,
      "status": "string",
      "verification_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `candidate_email` | string |  |
| `candidate_name` | string |  |
| `created_at` | date |  |
| `id` | string |  |
| `package.id` | string |  |
| `package.name` | string |  |
| `payment_status` | string |  |
| `reference` | string |  |
| `response_submitted` | boolean |  |
| `status` | string |  |
| `verification_id` | string |  |

## Native endpoint

Through the native Prembly API, this operation is `GET /requests/candidates/:reference/` (base URL `https://api.prembly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-candidate-request-detail.md) for the provider-specific parameters and requirements.

