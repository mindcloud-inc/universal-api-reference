# Prembly: Get Custom Package Detail

Retrieves a custom package from Prembly.

```
POST https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-custom-package-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prembly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-custom-package-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-custom-package-detail/run', {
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
      "allow_candidate_payment": true,
      "check_types": [
        "string"
      ],
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "is_active": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allow_candidate_payment` | boolean |  |
| `check_types[]` | string |  |
| `created_at` | date |  |
| `id` | string |  |
| `is_active` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native Prembly API, this operation is `GET /api/v1/api/bgc/packages/:packageId` (base URL `https://api.prembly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-custom-package-detail.md) for the provider-specific parameters and requirements.

