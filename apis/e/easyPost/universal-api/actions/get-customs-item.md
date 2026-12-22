# EasyPost: Get Customs Item

Retrieves details for a customs item from EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-customs-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-customs-item/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-customs-item/run', {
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
| `id` | string | yes | EasyPost CustomsItem ID, beginning with cstitem_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "hsTariffNumber": "string",
      "id": "string",
      "mode": "string",
      "object": "string",
      "originCountry": "string",
      "quantity": 1,
      "value": "string",
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `hsTariffNumber` | string |  |
| `id` | string |  |
| `mode` | string |  |
| `object` | string |  |
| `originCountry` | string |  |
| `quantity` | number |  |
| `value` | string |  |
| `weight` | number |  |

## Native endpoint

Through the native EasyPost API, this operation is `GET /customs_items/:id` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customs-item.md) for the provider-specific parameters and requirements.

