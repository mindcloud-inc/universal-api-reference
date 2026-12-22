# Zenvoices: List Payment Conditions

Retrieves payment conditions from your Zenvoices workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/zenvoices/actions/list-payment-conditions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenvoices `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenvoices/actions/list-payment-conditions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenvoices/actions/list-payment-conditions/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Returned records. |
| `totalCount` | number | Total available records. |

## Native endpoint

Through the native Zenvoices API, this operation is `POST /public-api/v1/paymentConditions/list` (base URL `https://app.zenvoices.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payment-conditions.md) for the provider-specific parameters and requirements.

