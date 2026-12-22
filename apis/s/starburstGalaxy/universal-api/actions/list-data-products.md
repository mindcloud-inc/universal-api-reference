# Starburst Galaxy: List data products



```
POST https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/list-data-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starburst Galaxy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/list-data-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/list-data-products/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageSize` | number | no | Page size, or 0 for the Starburst Galaxy API default. Current maximum is 100. Example: `100`. |
| `pageToken` | string | no | Pagination token returned by a previous Starburst Galaxy API response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextPageToken": "string",
      "result": [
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
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPageToken` | string |  |
| `result[].createdOn` | date |  |
| `result[].dataProductId` | string |  |
| `result[].defaultClusterId` | string |  |
| `result[].description` | string |  |
| `result[].modifiedOn` | date |  |
| `result[].name` | string |  |
| `result[].schemaName` | string |  |
| `result[].summary` | string |  |

## Native endpoint

Through the native Starburst Galaxy API, this operation is `GET /public/api/v1/dataProduct` (base URL `https://mindcloud.galaxy.starburst.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-data-products.md) for the provider-specific parameters and requirements.

