# Postmark: Get Delivery Stats

Retrieves delivery stats from Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-delivery-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-delivery-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-delivery-stats/run', {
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
      "Bounces": [
        [
          {}
        ]
      ],
      "InactiveMails": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Bounces[]` | array<object> |  |
| `Bounces[].Count` | number |  |
| `Bounces[].Name` | string |  |
| `Bounces[].Type` | string |  |
| `InactiveMails` | number |  |

## Native endpoint

Through the native Postmark API, this operation is `GET /deliverystats` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-delivery-stats.md) for the provider-specific parameters and requirements.

