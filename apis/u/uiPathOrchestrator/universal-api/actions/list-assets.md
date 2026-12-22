# UiPath Orchestrator: List assets



```
POST https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/list-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UiPath Orchestrator `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/list-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/list-assets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "BoolValue": true,
      "Id": 1,
      "IntValue": 1,
      "Name": "Ava Chen",
      "StringValue": "string",
      "Value": "string",
      "ValueScope": "string",
      "ValueType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BoolValue` | boolean |  |
| `Id` | number |  |
| `IntValue` | number |  |
| `Name` | string |  |
| `StringValue` | string |  |
| `Value` | string |  |
| `ValueScope` | string |  |
| `ValueType` | string |  |

## Native endpoint

Through the native UiPath Orchestrator API, this operation is `GET /odata/Assets` (base URL `https://cloud.uipath.com/{{credentials.organizationName}}/{{credentials.tenantName}}/orchestrator_`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-assets.md) for the provider-specific parameters and requirements.

