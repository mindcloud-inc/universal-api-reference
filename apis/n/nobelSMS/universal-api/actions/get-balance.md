# NobelSMS: Get Balance

Retrieves a balance from NobelSMS by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NobelSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-balance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "balance_updated": "string",
      "car_id": 1,
      "currency_code": "string",
      "descr": "string",
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number |  |
| `balance_updated` | string |  |
| `car_id` | number |  |
| `currency_code` | string |  |
| `descr` | string |  |
| `id` | number |  |

## Native endpoint

Through the native NobelSMS API, this operation is `GET /balance/:id` (base URL `https://api.nobelsms.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-balance.md) for the provider-specific parameters and requirements.

