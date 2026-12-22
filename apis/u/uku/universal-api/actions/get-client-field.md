# Uku: Get Client Field

Retrieves a client field from Uku.

```
POST https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-client-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uku `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-client-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientFieldId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-client-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientFieldId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientFieldId` | string | yes | Uku client field ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "data_column": "string",
      "default_title": "string",
      "group_name": "Ava Chen",
      "id": 1,
      "is_listed": 1,
      "is_visible": 1,
      "name": "Ava Chen",
      "required": 1,
      "sort_order": 1,
      "title": "string",
      "type": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `data_column` | string |  |
| `default_title` | string |  |
| `group_name` | string |  |
| `id` | number |  |
| `is_listed` | number |  |
| `is_visible` | number |  |
| `name` | string |  |
| `required` | number |  |
| `sort_order` | number |  |
| `title` | string |  |
| `type` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Uku API, this operation is `GET /client_fields/:clientFieldId` (base URL `https://app.getuku.com/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client-field.md) for the provider-specific parameters and requirements.

