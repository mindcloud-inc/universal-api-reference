# Vapi: Update File

Updates an existing file in Vapi.

```
POST https://connect.mindcloud.co/v2/universal/apps/vapi/actions/update-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vapi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vapi/actions/update-file/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vapi/actions/update-file/run', {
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
| `name` | string | no | This is the name of the file. This is just for your own reference. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bucket": "string",
      "bytes": 1,
      "createdAt": "string",
      "id": "string",
      "key": "string",
      "metadata": {},
      "mimetype": "string",
      "name": "Ava Chen",
      "object": "string",
      "orgId": "string",
      "originalName": "Ava Chen",
      "parsedTextBytes": 1,
      "parsedTextUrl": "https://example.com",
      "path": "string",
      "purpose": "string",
      "status": "string",
      "updatedAt": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucket` | string |  |
| `bytes` | number |  |
| `createdAt` | string | This is the ISO 8601 date-time string of when the file was created. |
| `id` | string | This is the unique identifier for the file. |
| `key` | string |  |
| `metadata` | object |  |
| `mimetype` | string |  |
| `name` | string | This is the name of the file. This is just for your own reference. |
| `object` | string |  |
| `orgId` | string | This is the unique identifier for the org that this file belongs to. |
| `originalName` | string |  |
| `parsedTextBytes` | number |  |
| `parsedTextUrl` | string |  |
| `path` | string |  |
| `purpose` | string |  |
| `status` | string |  |
| `updatedAt` | string | This is the ISO 8601 date-time string of when the file was last updated. |
| `url` | string |  |

## Native endpoint

Through the native Vapi API, this operation is `PATCH /file/:id` (base URL `https://api.vapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-file.md) for the provider-specific parameters and requirements.

