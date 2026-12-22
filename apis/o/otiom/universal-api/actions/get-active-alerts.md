# Otiom: Get Active Alerts

Retrieves active alerts from Otiom.

```
POST https://connect.mindcloud.co/v2/universal/apps/otiom/actions/get-active-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Otiom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/otiom/actions/get-active-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/otiom/actions/get-active-alerts/run', {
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
      "alerts": [
        {
          "active": true,
          "alertId": 1,
          "body": "string",
          "infoUrl": "https://example.com",
          "severity": 1
        }
      ],
      "updateChannels": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alerts[].active` | boolean |  |
| `alerts[].alertId` | number |  |
| `alerts[].body` | string |  |
| `alerts[].infoUrl` | string |  |
| `alerts[].severity` | number |  |
| `updateChannels[]` | string |  |

## Native endpoint

Through the native Otiom API, this operation is `GET /api/alerts/active` (base URL `https://api.otiom.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-active-alerts.md) for the provider-specific parameters and requirements.

