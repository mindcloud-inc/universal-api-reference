# Feathery: Retrieve Form Schema



```
POST https://connect.mindcloud.co/v2/universal/apps/feathery/actions/retrieve-form-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feathery `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feathery/actions/retrieve-form-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "form_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feathery/actions/retrieve-form-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "form_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `form_id` | string | yes | The ID of the form to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "form_id": "string",
      "form_internal_id": "string",
      "form_name": "Ava Chen",
      "integrations": [
        {}
      ],
      "rules": [
        {}
      ],
      "steps": [
        {}
      ],
      "translations": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `form_id` | string |  |
| `form_internal_id` | string |  |
| `form_name` | string |  |
| `integrations` | array<object> |  |
| `rules` | array<object> |  |
| `steps` | array<object> |  |
| `translations` | object |  |

## Native endpoint

Through the native Feathery API, this operation is `GET /api/form/:form_id/` (base URL `https://api.feathery.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-form-schema.md) for the provider-specific parameters and requirements.

