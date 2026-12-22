# Caltrain: List Node Service Alerts

Retrieves service alerts for a Caltrain node.

```
POST https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-node-service-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caltrain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-node-service-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nodeId": "7840"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-node-service-alerts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nodeId": "7840"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nodeId` | string | yes | Caltrain route or stop node identifier such as 7840. Example: `7840`. |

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

Through the native Caltrain API, this operation is `GET /gtfs/api/v1/servicealerts/:nodeId` (base URL `https://www.caltrain.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-node-service-alerts.md) for the provider-specific parameters and requirements.

