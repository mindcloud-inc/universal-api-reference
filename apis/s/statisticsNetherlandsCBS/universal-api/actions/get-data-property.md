# Statistics Netherlands CBS: Get Data Property

Retrieves a data property from a Statistics Netherlands CBS table.

```
POST https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-data-property/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statistics Netherlands CBS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-data-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "tableIdentifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-data-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "tableIdentifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric data property row ID. Required by the OData key path. |
| `tableIdentifier` | string | yes | CBS StatLine table identifier, for example 83765NED. Required by the service path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Description": "string",
      "ID": 1,
      "Key": "string",
      "MapYear": "string",
      "ParentID": 1,
      "Position": 1,
      "Title": "string",
      "Type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Description` | string |  |
| `ID` | number |  |
| `Key` | string |  |
| `MapYear` | string |  |
| `ParentID` | number |  |
| `Position` | number |  |
| `Title` | string |  |
| `Type` | string |  |

## Native endpoint

Through the native Statistics Netherlands CBS API, this operation is `GET /ODataApi/odata/{{tableIdentifier}}/DataProperties({{id}})` (base URL `https://opendata.cbs.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-property.md) for the provider-specific parameters and requirements.

