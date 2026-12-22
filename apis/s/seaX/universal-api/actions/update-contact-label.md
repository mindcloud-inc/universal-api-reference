# SeaX: Update Contact Label

Updates a contact label in the current SeaX workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaX/actions/update-contact-label/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaX/actions/update-contact-label/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactLabelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaX/actions/update-contact-label/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactLabelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactLabelId` | string | yes | Contact label identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "created_time": "string",
      "description": "string",
      "id": "string",
      "is_system": true,
      "name": "Ava Chen",
      "updated_time": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `created_time` | string |  |
| `description` | string |  |
| `id` | string |  |
| `is_system` | boolean |  |
| `name` | string |  |
| `updated_time` | string |  |

## Native endpoint

Through the native SeaX API, this operation is `PATCH /contact_labels/{contact_label_id}` (base URL `https://seax.seasalt.ai/seax-api/api/v1/workspace/{{credentials.workspaceId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact-label.md) for the provider-specific parameters and requirements.

