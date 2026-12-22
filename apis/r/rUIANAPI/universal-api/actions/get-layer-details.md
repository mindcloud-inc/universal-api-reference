# RUIAN: Get layer details

Retrieves layer details from RUIAN API.

```
POST https://connect.mindcloud.co/v2/universal/apps/rUIANAPI/actions/get-layer-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RUIAN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rUIANAPI/actions/get-layer-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "layerId": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rUIANAPI/actions/get-layer-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "layerId": "0"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "displayField": "string",
      "fields": [
        {}
      ],
      "geometryType": "string",
      "id": 1,
      "maxRecordCount": 1,
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `displayField` | string |  |
| `fields` | array<object> |  |
| `geometryType` | string |  |
| `id` | number |  |
| `maxRecordCount` | number |  |
| `name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native RUIAN API, this operation is `GET /{layerId}` (base URL `https://ags.cuzk.gov.cz/arcgis/rest/services/RUIAN/MapServer`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-layer-details.md) for the provider-specific parameters and requirements.

