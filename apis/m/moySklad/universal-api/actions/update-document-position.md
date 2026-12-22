# MoySklad: Update document position

Updates a document position in MoySklad.

```
POST https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/update-document-position/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoySklad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/update-document-position/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityType": "customerorder",
    "id": "28e45ad1-3d81-11f1-0a80-0b450021d671",
    "positionId": "89e05606-3ce8-11f1-0a80-161100021282",
    "quantity": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/update-document-position/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityType": "customerorder",
      "id": "28e45ad1-3d81-11f1-0a80-0b450021d671",
      "positionId": "89e05606-3ce8-11f1-0a80-161100021282",
      "quantity": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityType` | string | yes | MoySklad document type. Default: `customerorder`. |
| `id` | string | yes | MoySklad document ID. Default: `28e45ad1-3d81-11f1-0a80-0b450021d671`. |
| `positionId` | string | yes | MoySklad position ID. Default: `89e05606-3ce8-11f1-0a80-161100021282`. |
| `quantity` | number | yes | MoySklad quantity argument. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "meta": {},
      "price": 1,
      "quantity": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `meta` | object |  |
| `price` | number |  |
| `quantity` | number |  |

## Native endpoint

Through the native MoySklad API, this operation is `PUT entity/:entityType/:id/positions/:positionId` (base URL `https://api.moysklad.ru/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-document-position.md) for the provider-specific parameters and requirements.

