# WorkOS: Get a Directory Group

Retrieves a directory group from your WorkOS environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-directory-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WorkOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-directory-group/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workOS/actions/get-a-directory-group/run', {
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
| `id` | string | yes | Unique identifier for the Directory Group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "directory_id": "string",
      "id": "string",
      "idp_id": "string",
      "message": "string",
      "name": "Ava Chen",
      "object": "string",
      "organization_id": "string",
      "raw_attributes": {},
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
| `directory_id` | string | The identifier of the Directory the Directory Group belongs to. |
| `id` | string | Unique identifier for the Directory Group. |
| `idp_id` | string | Unique identifier for the group, assigned by the Directory Provider. Different Directory Providers use different ID formats. |
| `message` | string | WorkOS response field message. |
| `name` | string | The name of the Directory Group. |
| `object` | string | Distinguishes the Directory Group object. |
| `organization_id` | string | The identifier for the Organization in which the Directory resides. |
| `raw_attributes` | object | The raw attributes received from the directory provider. |
| `updated_at` | date | An ISO 8601 timestamp. |

## Native endpoint

Through the native WorkOS API, this operation is `GET /directory_groups/{id}` (base URL `https://api.workos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-directory-group.md) for the provider-specific parameters and requirements.

