# ProductPlan: Get Idea Form

Retrieves an idea form from ProductPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-idea-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProductPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-idea-form/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-idea-form/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "custom_dropdown_fields": [
        {}
      ],
      "custom_text_fields": [
        {}
      ],
      "id": 1,
      "instructions": "string",
      "is_enabled": true,
      "title": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `custom_dropdown_fields` | array<object> |  |
| `custom_text_fields` | array<object> |  |
| `id` | number |  |
| `instructions` | string |  |
| `is_enabled` | boolean |  |
| `title` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native ProductPlan API, this operation is `GET /discovery/idea_forms/:id` (base URL `https://app.productplan.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-idea-form.md) for the provider-specific parameters and requirements.

