# Griptape: List Data Sources

Finds data sources in Griptape.

```
POST https://connect.mindcloud.co/v2/universal/apps/griptape/actions/list-data-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Griptape `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/griptape/actions/list-data-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/griptape/actions/list-data-sources/run', {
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
      "data_connectors": [
        {
          "bucket_id": "string",
          "config": {
            "webscraper": {
              "urls": [
                "https://example.com"
              ]
            }
          },
          "created_at": "string",
          "created_by": "string",
          "data_connector_id": "string",
          "description": "string",
          "name": "Ava Chen",
          "organization_id": "string",
          "schedule_expression": "string",
          "transforms": [
            "string"
          ],
          "type": "string",
          "updated_at": "string"
        }
      ],
      "pagination": {
        "page_number": 1,
        "page_size": 1,
        "total_count": 1,
        "total_pages": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data_connectors[].bucket_id` | string |  |
| `data_connectors[].config.webscraper.urls` | array<string> |  |
| `data_connectors[].created_at` | string |  |
| `data_connectors[].created_by` | string |  |
| `data_connectors[].data_connector_id` | string |  |
| `data_connectors[].description` | string |  |
| `data_connectors[].name` | string |  |
| `data_connectors[].organization_id` | string |  |
| `data_connectors[].schedule_expression` | string |  |
| `data_connectors[].transforms` | array |  |
| `data_connectors[].type` | string |  |
| `data_connectors[].updated_at` | string |  |
| `pagination.page_number` | number |  |
| `pagination.page_size` | number |  |
| `pagination.total_count` | number |  |
| `pagination.total_pages` | number |  |

## Native endpoint

Through the native Griptape API, this operation is `GET /api/data-connectors` (base URL `https://cloud.griptape.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-data-sources.md) for the provider-specific parameters and requirements.

