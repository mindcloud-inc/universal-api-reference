# Pinata: Update File

Updates an existing file in Pinata.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinata/actions/update-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinata/actions/update-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "network": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinata/actions/update-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "network": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | ID of the target file. |
| `name` | string | no | Updated name for the target file. |
| `network` | string | yes | Target network (`public` or `private`). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cid": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "expires_at": "2026-05-07T12:00:00.000Z",
      "group_id": "string",
      "id": "string",
      "keyvalues": {},
      "mime_type": "string",
      "name": "Ava Chen",
      "number_of_files": 1,
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cid` | string |  |
| `created_at` | date |  |
| `expires_at` | date |  |
| `group_id` | string |  |
| `id` | string |  |
| `keyvalues` | object |  |
| `mime_type` | string |  |
| `name` | string |  |
| `number_of_files` | number |  |
| `size` | number |  |

## Native endpoint

Through the native Pinata API, this operation is `PUT /v3/files/:network/:id` (base URL `https://api.pinata.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-file.md) for the provider-specific parameters and requirements.

