# Department of Agriculture: List ARMS Variables

Retrieves ARMS variables from Department of Agriculture.

```
POST https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/list-arms-variables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Department of Agriculture `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/list-arms-variables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/list-arms-variables/run', {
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
      "abb": "string",
      "desc": "string",
      "group": 1,
      "header": "string",
      "invalid": true,
      "level": 1,
      "report_Num": 1,
      "reportHeader": "string",
      "seq": 1,
      "terms": "string",
      "unit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abb` | string | Variable abbreviation. |
| `desc` | string | Variable description. |
| `group` | number | Variable group number. |
| `header` | string | Variable display name. |
| `invalid` | boolean | Whether the variable is invalid. |
| `level` | number | Variable hierarchy level. |
| `report_Num` | number | Report number associated with the variable. |
| `reportHeader` | string | Report name associated with the variable. |
| `seq` | number | Variable sequence. |
| `terms` | string | Provider search terms. |
| `unit` | string | Variable unit. |

## Native endpoint

Through the native Department of Agriculture API, this operation is `GET /arms/variable` (base URL `https://api.ers.usda.gov/data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-arms-variables.md) for the provider-specific parameters and requirements.

