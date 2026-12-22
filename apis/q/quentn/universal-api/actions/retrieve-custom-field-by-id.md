# Quentn: Retrieve Custom Field by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/quentn/actions/retrieve-custom-field-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quentn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quentn/actions/retrieve-custom-field-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "field_id": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quentn/actions/retrieve-custom-field-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "field_id": "123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `field_id` | number | yes | The numeric Quentn custom field id to retrieve. Example: `123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultValue": "string",
      "description": "string",
      "fieldId": "string",
      "fieldName": "Ava Chen",
      "fieldType": "string",
      "label": "string",
      "multipleSelection": true,
      "required": true,
      "settings": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultValue` | string |  |
| `description` | string |  |
| `fieldId` | string |  |
| `fieldName` | string |  |
| `fieldType` | string |  |
| `label` | string |  |
| `multipleSelection` | boolean |  |
| `required` | boolean |  |
| `settings` | array<object> |  |
| `type` | string |  |

## Native endpoint

Through the native Quentn API, this operation is `GET /custom-fields/:field_id` (base URL `https://tbg6y3.us-1.quentn.com/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-custom-field-by-id.md) for the provider-specific parameters and requirements.

