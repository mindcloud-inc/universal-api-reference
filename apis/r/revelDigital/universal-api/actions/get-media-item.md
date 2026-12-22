# Revel Digital: Get Media Item



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-media-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-media-item/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-media-item/run', {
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
| `id` | string | yes | Unique identifier of the media asset. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "advertiser_id": "string",
      "end_date": "string",
      "file_name": "Ava Chen",
      "file_size": 1,
      "file_url": "https://example.com",
      "group_id": "string",
      "group_name": "Ava Chen",
      "height": 1,
      "id": "string",
      "is_shared": true,
      "mime_type": "string",
      "name": "Ava Chen",
      "sha_512": "string",
      "start_date": "string",
      "tags": "string",
      "thumbnail_url": "https://example.com",
      "uploaded_by_id": "string",
      "uploaded_on": "string",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `advertiser_id` | string |  |
| `end_date` | string |  |
| `file_name` | string |  |
| `file_size` | number |  |
| `file_url` | string |  |
| `group_id` | string |  |
| `group_name` | string |  |
| `height` | number |  |
| `id` | string |  |
| `is_shared` | boolean |  |
| `mime_type` | string |  |
| `name` | string |  |
| `sha_512` | string |  |
| `start_date` | string |  |
| `tags` | string |  |
| `thumbnail_url` | string |  |
| `uploaded_by_id` | string |  |
| `uploaded_on` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Revel Digital API, this operation is `GET /media/:id` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-media-item.md) for the provider-specific parameters and requirements.

