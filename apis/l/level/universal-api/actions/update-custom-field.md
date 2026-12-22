# Level: Update Custom Field

Updates an existing custom field in Level.

```
POST https://connect.mindcloud.co/v2/universal/apps/level/actions/update-custom-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Level `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/level/actions/update-custom-field/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/level/actions/update-custom-field/run', {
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
| `id` | string | yes | The ID of the custom field. |
| `name` | string | no | The updated name of the custom field. |
| `adminOnly` | boolean | no | Whether only administrators can view or edit this field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adminOnly": true,
      "id": "string",
      "name": "Ava Chen",
      "reference": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adminOnly` | boolean |  |
| `id` | string |  |
| `name` | string |  |
| `reference` | string |  |

## Native endpoint

Through the native Level API, this operation is `PATCH /custom_fields/{id}` (base URL `https://api.level.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-custom-field.md) for the provider-specific parameters and requirements.

