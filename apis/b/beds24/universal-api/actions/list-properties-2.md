# Beds24: List Properties

Retrieves properties from Beds24.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-properties-2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-properties-2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-properties-2/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "account": 1,
      "address": "string",
      "city": "string",
      "currency": "string",
      "id": 1,
      "name": "Ava Chen",
      "propertyType": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | number | Beds24 account ID owning the property. |
| `address` | string | Property street address. |
| `city` | string | Property city. |
| `currency` | string | Property currency. |
| `id` | number | Beds24 property ID. |
| `name` | string | Property name. |
| `propertyType` | string | Beds24 property type. |
| `state` | string | Property state or region. |

## Native endpoint

Through the native Beds24 API, this operation is `GET /properties` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-properties-2.md) for the provider-specific parameters and requirements.

