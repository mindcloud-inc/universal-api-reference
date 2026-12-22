# SuperOps IT: List Assets



```
POST https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/list-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperOps IT `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/list-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/list-assets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "getAssetList": {
        "assets": [
          {
            "assetClass": {
              "classId": "string",
              "name": "Ava Chen"
            },
            "assetId": "string",
            "lastCommunicatedTime": "2026-05-07T12:00:00.000Z",
            "lastReportedTime": "2026-05-07T12:00:00.000Z",
            "manufacturer": "string",
            "model": "string",
            "name": "Ava Chen",
            "requester": {
              "email": "ava@example.com",
              "name": "Ava Chen"
            },
            "serialNumber": "string",
            "site": {
              "id": "string",
              "name": "Ava Chen"
            },
            "status": "string"
          }
        ],
        "listInfo": {
          "page": 1,
          "pageSize": 1,
          "totalCount": 1
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `getAssetList.assets[].assetClass.classId` | string |  |
| `getAssetList.assets[].assetClass.name` | string |  |
| `getAssetList.assets[].assetId` | string |  |
| `getAssetList.assets[].lastCommunicatedTime` | date |  |
| `getAssetList.assets[].lastReportedTime` | date |  |
| `getAssetList.assets[].manufacturer` | string |  |
| `getAssetList.assets[].model` | string |  |
| `getAssetList.assets[].name` | string |  |
| `getAssetList.assets[].requester.email` | string |  |
| `getAssetList.assets[].requester.name` | string |  |
| `getAssetList.assets[].serialNumber` | string |  |
| `getAssetList.assets[].site.id` | string |  |
| `getAssetList.assets[].site.name` | string |  |
| `getAssetList.assets[].status` | string |  |
| `getAssetList.listInfo.page` | number |  |
| `getAssetList.listInfo.pageSize` | number |  |
| `getAssetList.listInfo.totalCount` | number |  |

## Native endpoint

Through the native SuperOps IT API, this operation is `POST /it` (base URL `https://api.superops.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-assets.md) for the provider-specific parameters and requirements.

