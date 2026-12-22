# Synchroteam: Get Part Detail

Retrieves a part from Synchroteam by supported identifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/get-part-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Synchroteam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/get-part-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifierType": "string",
    "identifierValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/get-part-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifierType": "string",
      "identifierValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifierType` | string | yes | Which identifier to use (for example: reference, id). |
| `identifierValue` | string | yes | The identifier value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": 1,
      "minQuantity": 1,
      "name": "Ava Chen",
      "price": 1,
      "reference": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | number |  |
| `minQuantity` | number |  |
| `name` | string |  |
| `price` | number |  |
| `reference` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Synchroteam API, this operation is `GET /Api/v2/Part/Details` (base URL `https://ws.synchroteam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-part-detail.md) for the provider-specific parameters and requirements.

