# Dachser: Get Routing

Retrieves routing details for a destination from Dachser.

```
POST https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-routing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dachser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-routing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "branchId": 1,
    "countryCode": "string",
    "postalCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-routing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "branchId": 1,
      "countryCode": "string",
      "postalCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `branchId` | number | yes | DACHSER dispatch branch number. |
| `division` | string | no | DACHSER division. Use T for industrial goods or F for food. Default: `T`. |
| `countryCode` | string | yes | Consignee ISO country code. |
| `postalCode` | string | yes | Consignee postal code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "printableRelation": "string",
      "relation": {},
      "relationCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `printableRelation` | string |  |
| `relation` | object |  |
| `relationCode` | string |  |

## Native endpoint

Through the native Dachser API, this operation is `GET /rest/v2/routings` (base URL `https://api-gateway.dachser.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-routing.md) for the provider-specific parameters and requirements.

