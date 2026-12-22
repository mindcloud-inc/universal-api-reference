# Printify: List Blueprint Variants

Retrieves blueprint variants from Printify.

```
POST https://connect.mindcloud.co/v2/universal/apps/printify/actions/list-blueprint-variants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Printify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printify/actions/list-blueprint-variants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blueprintId": "5",
    "printProviderId": "42"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printify/actions/list-blueprint-variants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blueprintId": "5",
      "printProviderId": "42"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `blueprintId` | number | yes | Printify blueprint id. Default: `5`. |
| `printProviderId` | number | yes | Printify print provider id. Default: `42`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "title": "string",
      "variants": [
        {
          "id": 1,
          "isEnabled": true,
          "price": 1,
          "title": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `title` | string |  |
| `variants` | array<object> |  |
| `variants[].id` | number |  |
| `variants[].isEnabled` | boolean |  |
| `variants[].price` | number |  |
| `variants[].title` | string |  |

## Native endpoint

Through the native Printify API, this operation is `GET /catalog/blueprints/:blueprint_id/print_providers/:print_provider_id/variants.json` (base URL `https://api.printify.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-blueprint-variants.md) for the provider-specific parameters and requirements.

