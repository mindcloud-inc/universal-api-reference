# Microsoft Power BI: Add Datasource User



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/gateways-add-datasource-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/gateways-add-datasource-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gatewayId": "string",
    "datasourceId": "string",
    "datasourceAccessRight": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/gateways-add-datasource-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gatewayId": "string",
      "datasourceId": "string",
      "datasourceAccessRight": {}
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
| `datasourceId` | string | yes | The data source ID |
| `datasourceAccessRight` | object | yes | The access right (permission level) that a user has on the data source |
| `displayName` | string | no | The display name of the principal |
| `emailAddress` | string | no | The email address of the user |
| `identifier` | string | no | The object ID of the principal |
| `principalType` | list | no | The principal type |
| `profile` | object | no | A Power BI service principal profile. Only relevant for Power BI Embedded multi-tenancy solution. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Power BI API returns.

## Native endpoint

Through the native Microsoft Power BI API, this operation is `POST gateways/[:gatewayId]/datasources/[:datasourceId]/users` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/gateways-add-datasource-user.md) for the provider-specific parameters and requirements.

