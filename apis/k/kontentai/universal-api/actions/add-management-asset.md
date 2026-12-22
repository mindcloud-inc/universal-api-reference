# Kontent.ai: Add management asset

Creates a new asset in Kontent.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/add-management-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kontent.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/add-management-asset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/add-management-asset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | object | yes | JSON request body for creating a Kontent.ai management asset. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "external_id": "string",
      "file_name": "Ava Chen",
      "id": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Asset description. |
| `external_id` | string | Asset external ID. |
| `file_name` | string | Asset file name. |
| `id` | string | Asset ID. |
| `title` | string | Asset title. |
| `url` | string | Asset URL. |

## Native endpoint

Through the native Kontent.ai API, this operation is `POST https://manage.kontent.ai/v2/projects/:environment_id/assets` (base URL `https://deliver.kontent.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-management-asset.md) for the provider-specific parameters and requirements.

