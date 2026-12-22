# DirectIQ: List Templates

Retrieves all templates from DirectIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-templates/run', {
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
      "nextPageToken": "string",
      "templates": [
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
| `nextPageToken` | string |  |
| `templates[]` | array<object> |  |
| `templates[].createdDate` | date |  |
| `templates[].html` | string |  |
| `templates[].id` | number |  |
| `templates[].isFavorite` | boolean |  |
| `templates[].jsonData` | string |  |
| `templates[].lastModified` | date |  |
| `templates[].name` | string |  |
| `templates[].subject` | string |  |
| `templates[].templateTags[]` | array<object> |  |
| `templates[].templateTags[].id` | number |  |
| `templates[].templateTags[].name` | string |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /core/template/list` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

