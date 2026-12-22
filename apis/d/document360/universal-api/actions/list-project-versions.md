# Document360: List Project Versions



```
POST https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-project-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document360 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-project-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-project-versions/run', {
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
      "baseVersionNumber": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isBeta": true,
      "isDeprecated": true,
      "isMainVersion": true,
      "isPublic": true,
      "languageVersions": [
        {}
      ],
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "order": 1,
      "slug": "string",
      "versionCodeName": "Ava Chen",
      "versionNumber": 1,
      "versionType": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseVersionNumber` | number |  |
| `createdAt` | date |  |
| `id` | string |  |
| `isBeta` | boolean |  |
| `isDeprecated` | boolean |  |
| `isMainVersion` | boolean |  |
| `isPublic` | boolean |  |
| `languageVersions` | array<object> |  |
| `modifiedAt` | date |  |
| `order` | number |  |
| `slug` | string |  |
| `versionCodeName` | string |  |
| `versionNumber` | number |  |
| `versionType` | number |  |

## Native endpoint

Through the native Document360 API, this operation is `GET /v2/ProjectVersions` (base URL `https://apihub.document360.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-versions.md) for the provider-specific parameters and requirements.

