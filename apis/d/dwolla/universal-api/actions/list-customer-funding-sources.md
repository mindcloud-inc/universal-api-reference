# Dwolla: List Customer Funding Sources

Retrieves funding sources for a Dwolla customer.

```
POST https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-customer-funding-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dwolla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-customer-funding-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-customer-funding-sources/run', {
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
| `id` | string | no | Dwolla customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_embedded": {},
      "_links": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_embedded` | object | Embedded funding source rows returned for the customer. |
| `_links` | object | HAL links for the customer funding-source collection. |

## Native endpoint

Through the native Dwolla API, this operation is `GET /customers/[:id]/funding-sources` (base URL `https://api-sandbox.dwolla.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-funding-sources.md) for the provider-specific parameters and requirements.

