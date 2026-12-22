# SeekTable: Get Report Info

Retrieves a SeekTable report by report ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/get-report-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeekTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/get-report-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reportId": "edb1ee25d81c4acd96d2c9d0f819afde"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/get-report-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reportId": "edb1ee25d81c4acd96d2c9d0f819afde"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reportId` | string | yes | GUID of the report saved in your SeekTable account. Example: `edb1ee25d81c4acd96d2c9d0f819afde`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canEdit": true,
      "canShareToTeam": true,
      "config": "string",
      "createDate": "string",
      "cubeId": "string",
      "id": "string",
      "isPublic": true,
      "isSubscribed": true,
      "name": "Ava Chen",
      "reportType": "string",
      "shared": true,
      "updateDate": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canEdit` | boolean |  |
| `canShareToTeam` | boolean |  |
| `config` | string |  |
| `createDate` | string |  |
| `cubeId` | string |  |
| `id` | string |  |
| `isPublic` | boolean |  |
| `isSubscribed` | boolean |  |
| `name` | string |  |
| `reportType` | string |  |
| `shared` | boolean |  |
| `updateDate` | string |  |
| `url` | string |  |

## Native endpoint

Through the native SeekTable API, this operation is `GET /api/report/:report_id` (base URL `https://www.seektable.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-report-info.md) for the provider-specific parameters and requirements.

