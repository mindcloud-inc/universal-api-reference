# Documently: Retrieve Storage Directory

Retrieves a storage directory from Documently.

```
POST https://connect.mindcloud.co/v2/universal/apps/documently/actions/retrieve-storage-directory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documently `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documently/actions/retrieve-storage-directory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documently/actions/retrieve-storage-directory/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `directoryId` | string | no | The storage directory id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@context": "string",
      "@id": "string",
      "@type": "string",
      "children": [
        {}
      ],
      "id": "string",
      "metadata": {},
      "name": "Ava Chen",
      "project": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | string |  |
| `@id` | string |  |
| `@type` | string |  |
| `children` | array<object> |  |
| `id` | string |  |
| `metadata` | object |  |
| `name` | string |  |
| `project` | string |  |

## Native endpoint

Through the native Documently API, this operation is `GET /storage-directories/:directoryId` (base URL `https://app.documently.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-storage-directory.md) for the provider-specific parameters and requirements.

