# Department of Agriculture: List ARMS Categories

Retrieves ARMS categories from Department of Agriculture.

```
POST https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/list-arms-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Department of Agriculture `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/list-arms-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/list-arms-categories/run', {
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
      "element_Dim": [
        {}
      ],
      "header": "string",
      "seq": 1,
      "terms": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abb` | string | Category abbreviation. |
| `desc` | string | Category description. |
| `element_Dim` | array<object> | Available values for the category. |
| `header` | string | Category name. |
| `seq` | number | Category sequence. |
| `terms` | string | Provider search terms. |

## Native endpoint

Through the native Department of Agriculture API, this operation is `GET /arms/category` (base URL `https://api.ers.usda.gov/data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-arms-categories.md) for the provider-specific parameters and requirements.

