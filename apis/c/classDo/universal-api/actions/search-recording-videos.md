# ClassDo: Search Recording Videos

Finds recording videos in ClassDo by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/classDo/actions/search-recording-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClassDo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classDo/actions/search-recording-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query SearchRecordingVideos { viewer { searchRecordingVideos(input: { where: { roomId: \"ROOM_ID\" } }) { totalCount edges { node { id } } } } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classDo/actions/search-recording-videos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query SearchRecordingVideos { viewer { searchRecordingVideos(input: { where: { roomId: \"ROOM_ID\" } }) { totalCount edges { node { id } } } } }"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL query payload. Default: `query SearchRecordingVideos { viewer { searchRecordingVideos(input: { where: { roomId: \"ROOM_ID\" } }) { totalCount edges { node { id } } } } }`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "viewer": {
          "searchRecordingVideos": {
            "edges": [
              {
                "node": {
                  "id": "string"
                }
              }
            ],
            "totalCount": 1
          }
        }
      },
      "errors": [
        {
          "message": "string"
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
| `data.viewer.searchRecordingVideos.edges[].node.id` | string |  |
| `data.viewer.searchRecordingVideos.totalCount` | number |  |
| `errors[].message` | string |  |

## Native endpoint

Through the native ClassDo API, this operation is `POST /graphql` (base URL `https://api.classdo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-recording-videos.md) for the provider-specific parameters and requirements.

