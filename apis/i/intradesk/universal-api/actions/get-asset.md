# Intradesk: Get Asset

Retrieves an asset from Intradesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/get-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intradesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/get-asset/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/get-asset/run', {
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
| `id` | string | yes | Asset identifier from Intradesk Settings API path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assetAddress": {},
      "assetAddressId": 1,
      "client": {},
      "clientId": 1,
      "description": "string",
      "id": 1,
      "inventoryNumber": "string",
      "isArchived": true,
      "isNameStartsFromInventory": true,
      "name": "Ava Chen",
      "nameManually": "Ava Chen",
      "ownerId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assetAddress` | object |  |
| `assetAddressId` | number |  |
| `client` | object |  |
| `clientId` | number |  |
| `description` | string |  |
| `id` | number |  |
| `inventoryNumber` | string |  |
| `isArchived` | boolean |  |
| `isNameStartsFromInventory` | boolean |  |
| `name` | string |  |
| `nameManually` | string |  |
| `ownerId` | number |  |

## Native endpoint

Through the native Intradesk API, this operation is `GET /settings/api/v1/Assets/{id}` (base URL `https://apigw.intradesk.ru`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-asset.md) for the provider-specific parameters and requirements.

