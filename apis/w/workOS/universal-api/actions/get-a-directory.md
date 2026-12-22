# WorkOS: Get a Directory

Retrieves a directory from your WorkOS environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-directory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WorkOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-directory/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-directory/run', {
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
| `id` | string | yes | Unique identifier for the Directory. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "domain": "string",
      "external_key": "string",
      "id": "string",
      "message": "string",
      "metadata": {},
      "name": "Ava Chen",
      "object": "string",
      "organization_id": "string",
      "state": "string",
      "type": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | An ISO 8601 timestamp. |
| `domain` | string | The URL associated with an Enterprise Client. |
| `external_key` | string | External Key for the Directory. |
| `id` | string | Unique identifier for the Directory. |
| `message` | string | WorkOS response field message. |
| `metadata` | object | Aggregate counts of directory users and groups synced from the provider. |
| `name` | string | The name of the directory. |
| `object` | string | Distinguishes the Directory object. |
| `organization_id` | string | The unique identifier for the Organization in which the directory resides. |
| `state` | string | Describes whether the Directory has been successfully connected to an external provider. |
| `type` | string | The type of external Directory Provider integrated with. |
| `updated_at` | date | An ISO 8601 timestamp. |

## Native endpoint

Through the native WorkOS API, this operation is `GET /directories/{id}` (base URL `https://api.workos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-directory.md) for the provider-specific parameters and requirements.

