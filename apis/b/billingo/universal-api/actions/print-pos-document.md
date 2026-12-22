# Billingo: Print POS Document

Retrieves a printable POS document from Billingo.

```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/print-pos-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/print-pos-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "0",
    "size": "80"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/print-pos-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "0",
      "size": "80"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Billingo document ID from the path. Default: `0`. |
| `size` | string | yes | POS print paper size required by Billingo. Default: `80`. Example: `80`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "file": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file` | string |  |

## Native endpoint

Through the native Billingo API, this operation is `GET /documents/:id/print/pos` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/print-pos-document.md) for the provider-specific parameters and requirements.

