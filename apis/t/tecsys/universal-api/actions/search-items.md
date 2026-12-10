# Tecsys: Search Items



```
GET https://connect.mindcloud.co/v1/universal/tecsys/latest/actions/search-items
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Tecsys `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/tecsys/latest/actions/search-items?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/tecsys/latest/actions/search-items?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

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

