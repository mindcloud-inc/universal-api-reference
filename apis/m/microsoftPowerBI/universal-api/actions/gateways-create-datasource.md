# Microsoft Power BI: Create Datasource



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/gateways-create-datasource/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/gateways-create-datasource/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gatewayId": "string",
    "connectionDetails": "string",
    "credentialDetails": {},
    "dataSourceName": "Ava Chen",
    "dataSourceType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/gateways-create-datasource/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gatewayId": "string",
      "connectionDetails": "string",
      "credentialDetails": {},
      "dataSourceName": "Ava Chen",
      "dataSourceType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gatewayId` | string | yes | The gateway ID. When using a gateway cluster, the gateway ID refers to the primary (first) gateway in the cluster. In such cases, gateway ID is similar to gateway cluster ID. |
| `connectionDetails` | string | yes | The connection details |
| `credentialDetails` | object | yes | The credential details |
| `dataSourceName` | string | yes | The data source name |
| `dataSourceType` | string | yes | The data source type |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Power BI API returns.

## Native endpoint

Through the native Microsoft Power BI API, this operation is `POST gateways/[:gatewayId]/datasources` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/gateways-create-datasource.md) for the provider-specific parameters and requirements.

