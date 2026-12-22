# VisionFly: Get Usage Statistics

Retrieves usage statistics from VisionFly.

```
POST https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/get-usage-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VisionFly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/get-usage-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/get-usage-statistics/run', {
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
      "bandwidth": {},
      "history": [
        {}
      ],
      "overage": {},
      "plan": "string",
      "projects": {},
      "storage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bandwidth` | object | Bandwidth usage details. |
| `history` | array<object> | Historical monthly usage. |
| `overage` | object | Overage and cost details. |
| `plan` | string | Current VisionFly plan. |
| `projects` | object | Project usage details. |
| `storage` | object | Storage usage details. |

## Native endpoint

Through the native VisionFly API, this operation is `GET /cdn/usage` (base URL `https://api.visionfly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usage-statistics.md) for the provider-specific parameters and requirements.

