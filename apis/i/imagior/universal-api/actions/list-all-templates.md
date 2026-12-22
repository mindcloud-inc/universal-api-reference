# Imagior: List All Templates

Retrieves templates from Imagior.

```
POST https://connect.mindcloud.co/v2/universal/apps/imagior/actions/list-all-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Imagior `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imagior/actions/list-all-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imagior/actions/list-all-templates/run', {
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
| `sort` | string | no | Sort by `createdAt` or `updatedAt`. Defaults to `updatedAt`. Default: `updatedAt`. |
| `order` | string | no | Sort order, either `asc` or `desc`. Defaults to `desc`. Default: `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the template was created. |
| `id` | string | Template ID. |
| `name` | string | Template name. |
| `updatedAt` | date | When the template was last updated. |

## Native endpoint

Through the native Imagior API, this operation is `GET /templates/all` (base URL `https://api.imagior.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-templates.md) for the provider-specific parameters and requirements.

