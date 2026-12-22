# Statistics Netherlands CBS: Get OData V4 Table Properties

Retrieves table properties from a Statistics Netherlands CBS dataset.

```
POST https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-table-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statistics Netherlands CBS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-table-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableIdentifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/get-o-data-v4-table-properties/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `tableIdentifier` | string | yes | CBS table identifier, such as 83765NED. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Catalog": "string",
      "DatasetType": "string",
      "Description": "string",
      "Identifier": "string",
      "Language": "string",
      "Modified": "2026-05-07T12:00:00.000Z",
      "ObservationCount": 1,
      "ReleaseDate": "2026-05-07T12:00:00.000Z",
      "Status": "string",
      "TemporalCoverage": "string",
      "Title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Catalog` | string | Catalog identifier. |
| `DatasetType` | string | Dataset type. |
| `Description` | string | Table description. |
| `Identifier` | string | Table identifier. |
| `Language` | string | Table language. |
| `Modified` | date | Last modified timestamp. |
| `ObservationCount` | number | Number of observations. |
| `ReleaseDate` | date | Release date. |
| `Status` | string | Dataset status. |
| `TemporalCoverage` | string | Temporal coverage. |
| `Title` | string | Table title. |

## Native endpoint

Through the native Statistics Netherlands CBS API, this operation is `GET https://datasets.cbs.nl/odata/v1/CBS/{{tableIdentifier}}/Properties` (base URL `https://opendata.cbs.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-o-data-v4-table-properties.md) for the provider-specific parameters and requirements.

