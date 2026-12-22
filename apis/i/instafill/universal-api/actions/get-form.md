# Instafill: Get Form



```
POST https://connect.mindcloud.co/v2/universal/apps/instafill/actions/get-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instafill `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instafill/actions/get-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instafill/actions/get-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "file_name": "Ava Chen",
      "form_id": "string",
      "form_url": "https://example.com",
      "id": "string",
      "object": "string",
      "processed": true,
      "uploading": true,
      "uploading_completed_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file_name` | string |  |
| `form_id` | string |  |
| `form_url` | string |  |
| `id` | string |  |
| `object` | string |  |
| `processed` | boolean |  |
| `uploading` | boolean |  |
| `uploading_completed_at` | string |  |

## Native endpoint

Through the native Instafill API, this operation is `GET /v1/forms/:id` (base URL `https://api.instafill.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form.md) for the provider-specific parameters and requirements.

