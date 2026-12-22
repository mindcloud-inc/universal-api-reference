# Frappe: Delete Document V1 Alias

Deletes a document from a Frappe DocType.

```
POST https://connect.mindcloud.co/v2/universal/apps/frappe/actions/delete-document-v1-alias/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frappe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frappe/actions/delete-document-v1-alias/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frappe/actions/delete-document-v1-alias/run', {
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Delete confirmation returned by Frappe. |

## Native endpoint

Through the native Frappe API, this operation is `DELETE /api/v1/resource/{{arguments.doctype}}/{{arguments.documentName}}` (base URL `{{credentials.siteUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-document-v1-alias.md) for the provider-specific parameters and requirements.

