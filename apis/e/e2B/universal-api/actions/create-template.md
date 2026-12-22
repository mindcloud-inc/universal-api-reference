# E2B: Create Template

Creates a new template in E2B.

```
POST https://connect.mindcloud.co/v2/universal/apps/e2B/actions/create-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a E2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/e2B/actions/create-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/e2B/actions/create-template/run', {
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
      "aliases": [
        "string"
      ],
      "buildID": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": {},
      "lastSpawnedAt": "2026-05-07T12:00:00.000Z",
      "names": [
        "Ava Chen"
      ],
      "public": true,
      "templateID": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aliases` | array<string> | Template aliases. |
| `buildID` | string | Identifier of the last successful build for the template. |
| `createdAt` | date | Creation time. |
| `createdBy` | object | Creator details. |
| `lastSpawnedAt` | date | Last time a sandbox was spawned from the template. |
| `names` | array<string> | Template names. |
| `public` | boolean | Whether the template is public. |
| `templateID` | string | Identifier of the template. |
| `updatedAt` | date | Last update time. |

## Native endpoint

Through the native E2B API, this operation is `POST /templates` (base URL `https://api.e2b.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-template.md) for the provider-specific parameters and requirements.

