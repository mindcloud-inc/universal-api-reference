# HR Partner: List Performance Reviews



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-performance-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-performance-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-performance-reviews/run', {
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
      "assignedAt": "2026-05-07T12:00:00.000Z",
      "completedAt": "2026-05-07T12:00:00.000Z",
      "employee": {},
      "id": 1,
      "responses": [
        {}
      ],
      "reviewDate": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "template": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedAt` | date |  |
| `completedAt` | date |  |
| `employee` | object |  |
| `id` | number |  |
| `responses` | array<object> |  |
| `reviewDate` | date |  |
| `status` | string |  |
| `template` | string |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /performances` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-performance-reviews.md) for the provider-specific parameters and requirements.

