# RUIAN: Query layer features

Retrieves layer features from RUIAN API.

```
POST https://connect.mindcloud.co/v2/universal/apps/rUIANAPI/actions/query-layer-features/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RUIAN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rUIANAPI/actions/query-layer-features/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "layerId": "0",
    "where": "1=1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rUIANAPI/actions/query-layer-features/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "layerId": "0",
      "where": "1=1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `layerId` | number | yes | Numeric RUIAN layer ID, for example 0 for ParcelaDefinicniBod. Example: `0`. |
| `where` | string | yes | ArcGIS where clause used to filter returned features. Default: `1=1`. Example: `1=1`. |
| `outFields` | string | no | Comma-separated field list to include in the response. Default: `*`. Example: `*`. |
| `returnGeometry` | boolean | no | Return feature geometries in addition to attributes. |
| `resultRecordCount` | number | no | Maximum number of rows to return. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayFieldName": "Ava Chen",
      "exceededTransferLimit": true,
      "features": [
        {}
      ],
      "fieldAliases": {},
      "fields": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayFieldName` | string |  |
| `exceededTransferLimit` | boolean |  |
| `features` | array<object> |  |
| `fieldAliases` | object |  |
| `fields` | array<object> |  |

## Native endpoint

Through the native RUIAN API, this operation is `GET /{layerId}/query` (base URL `https://ags.cuzk.gov.cz/arcgis/rest/services/RUIAN/MapServer`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-layer-features.md) for the provider-specific parameters and requirements.

