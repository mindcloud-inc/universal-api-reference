# Airslate: Get Template Document by ID

Retrieves a template document by ID from airSlate.

```
POST https://connect.mindcloud.co/v2/universal/apps/airslate/actions/get-template-document-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airslate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airslate/actions/get-template-document-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airslate/actions/get-template-document-by-id/run', {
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
      "created_at": "string",
      "fields": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "type": "string",
      "uid": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `fields` | array<object> |  |
| `id` | string |  |
| `name` | string |  |
| `type` | string |  |
| `uid` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Airslate API, this operation is `GET /organizations/{organization_id}/templates/{template_id}/documents/{document_id}` (base URL `https://api.airslate.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-document-by-id.md) for the provider-specific parameters and requirements.

