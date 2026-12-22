# DirectIQ: Get a template

Retrieves a template from DirectIQ by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-template/run', {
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
      "createdDate": "2026-05-07T12:00:00.000Z",
      "html": "string",
      "id": 1,
      "isFavorite": true,
      "jsonData": "string",
      "lastModified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "subject": "string",
      "templateTags": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdDate` | date |  |
| `html` | string |  |
| `id` | number |  |
| `isFavorite` | boolean |  |
| `jsonData` | string |  |
| `lastModified` | date |  |
| `name` | string |  |
| `subject` | string |  |
| `templateTags[]` | array<object> |  |
| `templateTags[].id` | number |  |
| `templateTags[].name` | string |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /core/template/get/{id}` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-template.md) for the provider-specific parameters and requirements.

