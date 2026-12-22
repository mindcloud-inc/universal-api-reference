# Starburst Galaxy: Get data product



```
POST https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-data-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starburst Galaxy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-data-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataProductId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-data-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataProductId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataProductId` | string | yes | Starburst Galaxy data product ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "2026-05-07T12:00:00.000Z",
      "dataProductId": "string",
      "defaultClusterId": "string",
      "description": "string",
      "modifiedOn": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "schemaName": "Ava Chen",
      "summary": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | date |  |
| `dataProductId` | string |  |
| `defaultClusterId` | string |  |
| `description` | string |  |
| `modifiedOn` | date |  |
| `name` | string |  |
| `schemaName` | string |  |
| `summary` | string |  |

## Native endpoint

Through the native Starburst Galaxy API, this operation is `GET /public/api/v1/dataProduct/{dataProductId}` (base URL `https://mindcloud.galaxy.starburst.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-product.md) for the provider-specific parameters and requirements.

