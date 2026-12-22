# Gridly: List Records

Finds records in a specific Gridly view.

```
POST https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gridly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "viewId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "viewId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `viewId` | string | yes | The unique identifier of the view whose records you want to list. |
| `columnIds` | string | no | A comma-separated list of column IDs to include in the response. |
| `fetchFileOption` | string | no | How file cells should be represented. Supported values include `id`, `name`, and `all`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | object | no | Gridly paging object with `offset` and `limit`. |
| `query` | object | no | Gridly filter object keyed by column ID and operator. |
| `sort` | object | no | Gridly sort object keyed by column ID and direction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cells": [
        {}
      ],
      "id": "string",
      "path": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cells` | array<object> | Cells contained in the record. |
| `id` | string | Record ID. |
| `path` | string | Folder path for the record. |

## Native endpoint

Through the native Gridly API, this operation is `GET /views/:viewId/records` (base URL `https://api.gridly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-records.md) for the provider-specific parameters and requirements.

