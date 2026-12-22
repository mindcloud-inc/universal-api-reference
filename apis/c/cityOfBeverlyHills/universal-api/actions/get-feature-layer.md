# City of Beverly Hills: Get Layer

Retrieves feature layer details from City of Beverly Hills.

```
POST https://connect.mindcloud.co/v2/universal/apps/cityOfBeverlyHills/actions/get-feature-layer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a City of Beverly Hills `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cityOfBeverlyHills/actions/get-feature-layer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "layerId": "string",
    "serviceName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cityOfBeverlyHills/actions/get-feature-layer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "layerId": "string",
      "serviceName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `layerId` | string | yes | Layer identifier within the FeatureServer. |
| `serviceName` | string | yes | ArcGIS service folder or service name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentVersion": 1,
      "fields": [
        [
          {}
        ]
      ],
      "geometryType": "string",
      "id": 1,
      "name": "Ava Chen",
      "objectIdField": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentVersion` | number | ArcGIS REST API version for the layer response. |
| `fields[]` | array<object> | Layer field metadata. |
| `fields[].alias` | string | Field alias. |
| `fields[].name` | string | Field name. |
| `fields[].type` | string | Field type. |
| `geometryType` | string | Geometry type returned by the layer. |
| `id` | number | Layer id. |
| `name` | string | Layer name. |
| `objectIdField` | string | Object id field name. |
| `type` | string | Layer type. |

## Native endpoint

Through the native City of Beverly Hills API, this operation is `GET :serviceName/FeatureServer/:layerId` (base URL `https://services5.arcgis.com/7CXE3aevo18HlHBC/arcgis/rest/services`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-feature-layer.md) for the provider-specific parameters and requirements.

