# Deel: List Contract Invoice Adjustments

Retrieves invoice adjustments for a contract from Deel.

```
POST https://connect.mindcloud.co/v2/universal/apps/deel/actions/list-contract-invoice-adjustments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deel/actions/list-contract-invoice-adjustments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deel/actions/list-contract-invoice-adjustments/run', {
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
      "data": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |

## Native endpoint

Through the native Deel API, this operation is `GET /contracts/:contract_id/invoice-adjustments` (base URL `https://api.letsdeel.com/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contract-invoice-adjustments.md) for the provider-specific parameters and requirements.

