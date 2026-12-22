# Microsoft Power BI: Datasets PutTableInGroup



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/push-datasets-datasets-puttable-in-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/push-datasets-datasets-puttable-in-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string",
    "datasetId": "string",
    "tableName": "Ava Chen",
    "columns[]": [
      {}
    ],
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/push-datasets-datasets-puttable-in-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string",
      "datasetId": "string",
      "tableName": "Ava Chen",
      "columns[]": [{}],
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The workspace ID |
| `datasetId` | string | yes | The dataset ID |
| `tableName` | string | yes | The table name |
| `columns[]` | array<object> | yes | The column schema for this table |
| `name` | string | yes | The table name |
| `description` | string | no | The table description |
| `isHidden` | boolean | no | Optional. Whether this dataset table is hidden. |
| `measures[]` | array<object> | no | The measures within this table |
| `rows[]` | array<object> | no | The data rows within this table |
| `source[]` | array<object> | no | The table source |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Power BI API returns.

## Native endpoint

Through the native Microsoft Power BI API, this operation is `PUT groups/[:groupId]/datasets/[:datasetId]/tables/[:tableName]` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/push-datasets-datasets-puttable-in-group.md) for the provider-specific parameters and requirements.

