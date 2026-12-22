# Caltrain: List Service Alerts

Retrieves Caltrain service alerts.

```
POST https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-service-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caltrain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-service-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-service-alerts/run', {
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
      "Alert": {},
      "Id": "string",
      "Source": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Alert` | object |  |
| `Id` | string |  |
| `Source` | string |  |

## Native endpoint

Through the native Caltrain API, this operation is `GET /gtfs/api/v1/servicealerts/Caltrain` (base URL `https://www.caltrain.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-service-alerts.md) for the provider-specific parameters and requirements.

