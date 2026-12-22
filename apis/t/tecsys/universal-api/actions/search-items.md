# Tecsys: Search Items



```
POST https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/search-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tecsys `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/search-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/search-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `item` | string | no | Tecsys item code to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "DefaultSellingUom": "string",
      "Description1": "string",
      "Item": "string",
      "Organization": "string",
      "Status": "string",
      "StockingUom": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DefaultSellingUom` | string | Tecsys default selling unit of measure |
| `Description1` | string | Item description |
| `Item` | string | Tecsys item code |
| `Organization` | string | Tecsys organization |
| `Status` | string | Item status |
| `StockingUom` | string | Tecsys stocking unit of measure |

## Native endpoint

Through the native Tecsys API, this operation is `POST /itopia/ws/DmsWebService` (base URL `https://prosol-test.npr.app.tecsys.cloud:443`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-items.md) for the provider-specific parameters and requirements.

