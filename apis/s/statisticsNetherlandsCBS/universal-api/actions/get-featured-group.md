# Statistics Netherlands CBS: Get Featured Group

Retrieves a featured group from Statistics Netherlands CBS.

```
POST https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-featured-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statistics Netherlands CBS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-featured-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-featured-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric featured group ID. Required by the OData key path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Catalog": "string",
      "Description": "string",
      "ID": 1,
      "Language": "string",
      "Number": "string",
      "Title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Catalog` | string |  |
| `Description` | string |  |
| `ID` | number |  |
| `Language` | string |  |
| `Number` | string |  |
| `Title` | string |  |

## Native endpoint

Through the native Statistics Netherlands CBS API, this operation is `GET /ODataCatalog/Featured({{id}})` (base URL `https://opendata.cbs.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-featured-group.md) for the provider-specific parameters and requirements.

