# YepCode: Get storage objects

Retrieves storage object records from YepCode.

```
POST https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-storage-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YepCode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-storage-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-storage-objects/run', {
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
| `prefix` | string | no | Filter results to include only objects whose names begin with this prefix. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "link": "https://example.com",
      "md5Hash": "string",
      "name": "Ava Chen",
      "size": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string | MIME content type of the object |
| `createdAt` | date | Timestamp when the object was created |
| `link` | string | Provider link to the stored object |
| `md5Hash` | string | MD5 hash of the stored object |
| `name` | string | Object filename in storage |
| `size` | number | Object size in bytes |
| `updatedAt` | date | Timestamp when the object was last updated |

## Native endpoint

Through the native YepCode API, this operation is `GET /storage/objects` (base URL `https://cloud.yepcode.io/api/{{credentials.team}}/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-storage-objects.md) for the provider-specific parameters and requirements.

