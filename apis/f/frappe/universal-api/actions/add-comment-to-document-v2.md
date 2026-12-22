# Frappe: Add Comment To Document V2

Adds a comment to a Frappe document.

```
POST https://connect.mindcloud.co/v2/universal/apps/frappe/actions/add-comment-to-document-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frappe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frappe/actions/add-comment-to-document-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frappe/actions/add-comment-to-document-v2/run', {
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
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Document returned after the comment is added. |

## Native endpoint

Through the native Frappe API, this operation is `POST /api/v2/document/{{arguments.doctype}}/{{arguments.documentName}}/method/add_comment` (base URL `{{credentials.siteUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-comment-to-document-v2.md) for the provider-specific parameters and requirements.

