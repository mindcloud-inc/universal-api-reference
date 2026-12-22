# Pitchbox: Get Reports Info



```
POST https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/get-reports-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pitchbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/get-reports-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/get-reports-info/run', {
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
      "campaignCount": 1,
      "campaignsOverTime": [
        {}
      ],
      "outreachOverTime": [
        {}
      ],
      "respondedCount": 1,
      "responsesByAttempt": [
        {}
      ],
      "sentCount": 1,
      "wonCount": 1,
      "wonLostOverTime": [
        {}
      ],
      "workflowOverTime": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignCount` | number |  |
| `campaignsOverTime` | array<object> |  |
| `outreachOverTime` | array<object> |  |
| `respondedCount` | number |  |
| `responsesByAttempt` | array<object> |  |
| `sentCount` | number |  |
| `wonCount` | number |  |
| `wonLostOverTime` | array<object> |  |
| `workflowOverTime` | array<object> |  |

## Native endpoint

Through the native Pitchbox API, this operation is `GET /api/reports` (base URL `https://apiv2.pitchbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reports-info.md) for the provider-specific parameters and requirements.

