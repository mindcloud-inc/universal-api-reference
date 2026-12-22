# Feathery: List All Data for a User



```
POST https://connect.mindcloud.co/v2/universal/apps/feathery/actions/list-all-data-for-a-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feathery `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feathery/actions/list-all-data-for-a-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feathery/actions/list-all-data-for-a-user/run', {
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
| `id` | string | no | The user ID whose submitted field data you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "display_text": "string",
      "hidden": true,
      "id": "string",
      "internal_id": "string",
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
| `created_at` | date | When the field was created. |
| `display_text` | string | The human-friendly field label. |
| `hidden` | boolean | Whether the field is hidden. |
| `id` | string | The field ID. |
| `internal_id` | string | The stable Feathery field identifier. |
| `type` | string | The field type. |
| `updated_at` | date | When the field was last updated. |

## Native endpoint

Through the native Feathery API, this operation is `GET /api/field/` (base URL `https://api.feathery.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-data-for-a-user.md) for the provider-specific parameters and requirements.

