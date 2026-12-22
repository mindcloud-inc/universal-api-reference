# HackMD: Create Note



```
POST https://connect.mindcloud.co/v2/universal/apps/hackMD/actions/create-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HackMD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hackMD/actions/create-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hackMD/actions/create-note/run', {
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
| `title` | string | no |  |
| `content` | string | no |  |
| `description` | string | no |  |
| `tags[]` | array<string> | no |  |
| `readPermission` | string | no |  |
| `writePermission` | string | no |  |
| `parentFolderId` | string | no |  |
| `permalink` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "createdAt": 1,
      "description": "string",
      "id": "string",
      "lastChangedAt": 1,
      "lastChangeUser": {},
      "permalink": "https://example.com",
      "publishedAt": 1,
      "publishLink": "https://example.com",
      "publishType": "string",
      "readPermission": "string",
      "shortId": "string",
      "tags": [
        "string"
      ],
      "tagsUpdatedAt": 1,
      "teamPath": "string",
      "title": "string",
      "titleUpdatedAt": 1,
      "userPath": "string",
      "writePermission": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string |  |
| `createdAt` | number |  |
| `description` | string |  |
| `id` | string |  |
| `lastChangedAt` | number |  |
| `lastChangeUser` | object |  |
| `permalink` | string |  |
| `publishedAt` | number |  |
| `publishLink` | string |  |
| `publishType` | string |  |
| `readPermission` | string |  |
| `shortId` | string |  |
| `tags` | array<string> |  |
| `tagsUpdatedAt` | number |  |
| `teamPath` | string |  |
| `title` | string |  |
| `titleUpdatedAt` | number |  |
| `userPath` | string |  |
| `writePermission` | string |  |

## Native endpoint

Through the native HackMD API, this operation is `POST /notes` (base URL `https://api.hackmd.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-note.md) for the provider-specific parameters and requirements.

