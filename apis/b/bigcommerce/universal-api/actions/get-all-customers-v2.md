# BigCommerce: Get All Customers (v2)



```
POST https://connect.mindcloud.co/v2/universal/apps/bigcommerce/actions/get-all-customers-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigcommerce/actions/get-all-customers-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigcommerce/actions/get-all-customers-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | string | no | Accepts multiple values as an array. |
| `id:in` | string | no | Get a specific customer by their ID Accepts multiple values in one string. |
| `name:in` | string | no | Filter items by first_name and last_name. name=james moriarty Type: array[string] Accepts multiple values as an array. |
| `email:in` | string | no | Filter items by email. email:in=janedoe@example.com Accepts multiple values as an array. |
| `date_modified:min` | string | no | Filter items by minimum date modified, for example, 2024-05-14T09:34:00 or 2024-05-14. Returns customers modified after this date. |
| `nameLike` | string | no | Accepts multiple values as an array. |
| `phoneIn` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BigCommerce API returns.

## Native endpoint

Through the native BigCommerce API, this operation is `GET /v2/customers` (base URL `https://api.bigcommerce.com/stores/{{credentials.storeHash}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-customers-v2.md) for the provider-specific parameters and requirements.

