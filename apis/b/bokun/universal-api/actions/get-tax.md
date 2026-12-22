# Bokun: Get Tax

Retrieves a tax by ID from Bokun.

```
POST https://connect.mindcloud.co/v2/universal/apps/bokun/actions/get-tax/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bokun `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bokun/actions/get-tax/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taxId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bokun/actions/get-tax/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taxId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taxId` | number | yes | The Bokun tax ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "components": [
        {}
      ],
      "id": 1,
      "included": true,
      "percentage": "string",
      "roundingMode": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `components` | array<object> |  |
| `id` | number |  |
| `included` | boolean |  |
| `percentage` | string |  |
| `roundingMode` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Bokun API, this operation is `GET /restapi/v2.0/tax/:taxId` (base URL `https://api.bokun.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tax.md) for the provider-specific parameters and requirements.

