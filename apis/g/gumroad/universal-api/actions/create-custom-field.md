# Gumroad: Create Custom Field

Creates a new custom field in Gumroad.

```
POST https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/create-custom-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gumroad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/create-custom-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string",
    "name": "Ava Chen",
    "required": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/create-custom-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string",
      "name": "Ava Chen",
      "required": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | The product ID. |
| `name` | string | yes | The custom field name. |
| `required` | boolean | yes | Whether the custom field is required. |
| `variant` | string | no | The variant this custom field applies to, when applicable. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customField": {
        "name": "Ava Chen",
        "required": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customField` | object |  |
| `customField.name` | string |  |
| `customField.required` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Gumroad API, this operation is `POST /products/:product_id/custom_fields` (base URL `https://api.gumroad.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-custom-field.md) for the provider-specific parameters and requirements.

