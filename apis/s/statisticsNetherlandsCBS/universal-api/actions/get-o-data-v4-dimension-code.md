# Statistics Netherlands CBS: Get OData V4 Dimension Code

Retrieves a dimension code from a Statistics Netherlands CBS dataset.

```
POST https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-dimension-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statistics Netherlands CBS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-dimension-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dimensionIdentifier": "string",
    "identifier": "string",
    "tableIdentifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-dimension-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dimensionIdentifier": "string",
      "identifier": "string",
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
| `dimensionIdentifier` | string | yes | OData v4 dimension identifier prefix, such as WijkenEnBuurten. |
| `identifier` | string | yes | OData v4 dimension code identifier, such as NL00. |
| `tableIdentifier` | string | yes | CBS table identifier, such as 83765NED. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Description": "string",
      "DetailRegionCode": "string",
      "DimensionGroupId": "string",
      "Identifier": "string",
      "Index": 1,
      "Title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Description` | string | Dimension code description. |
| `DetailRegionCode` | string | Detailed regional code when present. |
| `DimensionGroupId` | string | Dimension group id. |
| `Identifier` | string | Dimension code identifier. |
| `Index` | number | Ordering index. |
| `Title` | string | Dimension code title. |

## Native endpoint

Through the native Statistics Netherlands CBS API, this operation is `GET https://datasets.cbs.nl/odata/v1/CBS/{{tableIdentifier}}/{{dimensionIdentifier}}Codes('{{identifier}}')` (base URL `https://opendata.cbs.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-o-data-v4-dimension-code.md) for the provider-specific parameters and requirements.

