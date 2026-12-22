# ThingsBoard: List Asset Infos

Retrieves asset info records from ThingsBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/list-asset-infos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/list-asset-infos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageSize": 1,
    "page": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/list-asset-infos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageSize": 1,
      "page": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageSize` | number | yes | Maximum number of asset info records to return in one page. |
| `page` | number | yes | Zero-based page number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "assetProfileId": {
            "id": "string"
          },
          "createdTime": 1,
          "id": {
            "entityType": "string",
            "id": "string"
          },
          "label": "string",
          "name": "Ava Chen",
          "ownerName": "Ava Chen",
          "type": "string",
          "version": 1
        }
      ],
      "hasNext": true,
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].assetProfileId.id` | string |  |
| `data[].createdTime` | number |  |
| `data[].id.entityType` | string |  |
| `data[].id.id` | string |  |
| `data[].label` | string |  |
| `data[].name` | string |  |
| `data[].ownerName` | string |  |
| `data[].type` | string |  |
| `data[].version` | number |  |
| `hasNext` | boolean |  |
| `totalElements` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native ThingsBoard API, this operation is `GET /assetInfos/all` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-asset-infos.md) for the provider-specific parameters and requirements.

