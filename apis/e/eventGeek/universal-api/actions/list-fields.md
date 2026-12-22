# EventGeek: List Fields

Retrieves custom field records from EventGeek.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventGeek/actions/list-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EventGeek `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventGeek/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields_for": "Event"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventGeek/actions/list-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields_for": "Event"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields_for` | string | yes | Object type to list fields for: Event, Company, or Contact. Default: `Event`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "field_for": "string",
      "field_type": "string",
      "id": "string",
      "label": "string",
      "name": "Ava Chen",
      "options": [
        "string"
      ],
      "required": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `field_for` | string |  |
| `field_type` | string |  |
| `id` | string |  |
| `label` | string |  |
| `name` | string |  |
| `options` | array<string> |  |
| `required` | boolean |  |

## Native endpoint

Through the native EventGeek API, this operation is `GET /fields` (base URL `https://app.circa.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fields.md) for the provider-specific parameters and requirements.

