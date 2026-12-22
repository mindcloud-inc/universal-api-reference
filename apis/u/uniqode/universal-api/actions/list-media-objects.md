# Uniqode: List Media Objects

Retrieves media objects from your Uniqode account.

```
POST https://connect.mindcloud.co/v2/universal/apps/uniqode/actions/list-media-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uniqode `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniqode/actions/list-media-objects/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniqode/actions/list-media-objects/run', {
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
      "count": 1,
      "next": "string",
      "previous": "string",
      "results": [
        {
          "content_type": "string",
          "created": "2026-05-07T12:00:00.000Z",
          "folder": 1,
          "id": 1,
          "maintainer": 1,
          "modified": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen",
          "organization": 1,
          "s3_object_key": "string",
          "status": "string",
          "typeform_compatible": true,
          "typeform_url": "https://example.com",
          "url": "https://example.com",
          "visible": true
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
| `count` | number |  |
| `next` | string |  |
| `previous` | string |  |
| `results` | array<object> |  |
| `results[].content_type` | string |  |
| `results[].created` | date |  |
| `results[].folder` | number |  |
| `results[].id` | number |  |
| `results[].maintainer` | number |  |
| `results[].modified` | date |  |
| `results[].name` | string |  |
| `results[].organization` | number |  |
| `results[].s3_object_key` | string |  |
| `results[].status` | string |  |
| `results[].typeform_compatible` | boolean |  |
| `results[].typeform_url` | string |  |
| `results[].url` | string |  |
| `results[].visible` | boolean |  |

## Native endpoint

Through the native Uniqode API, this operation is `GET /media/` (base URL `https://api.uniqode.com/api/2.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-media-objects.md) for the provider-specific parameters and requirements.

