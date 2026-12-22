# Speak Ai: List Folders

Retrieves folders from Speak Ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/list-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Speak Ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/list-folders/run', {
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
      "folders": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "folderId": "string",
          "name": "Ava Chen",
          "showOrder": 1,
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "user": {
            "firstName": "Ava",
            "lastName": "Chen",
            "picture": "string"
          },
          "userId": "string"
        }
      ],
      "pages": 1,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folders[].createdAt` | date |  |
| `folders[].description` | string |  |
| `folders[].folderId` | string |  |
| `folders[].name` | string |  |
| `folders[].showOrder` | number |  |
| `folders[].updatedAt` | date |  |
| `folders[].user.firstName` | string |  |
| `folders[].user.lastName` | string |  |
| `folders[].user.picture` | string |  |
| `folders[].userId` | string |  |
| `pages` | number |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Speak Ai API, this operation is `GET /folder` (base URL `https://api.speakai.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-folders.md) for the provider-specific parameters and requirements.

