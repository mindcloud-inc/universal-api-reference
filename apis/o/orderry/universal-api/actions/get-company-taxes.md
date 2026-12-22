# Orderry: Get Company Taxes

Retrieves company tax rates from Orderry.

```
POST https://connect.mindcloud.co/v2/universal/apps/orderry/actions/get-company-taxes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orderry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderry/actions/get-company-taxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderry/actions/get-company-taxes/run', {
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
      "id": 1,
      "is_enabled": true,
      "name": "Ava Chen",
      "rate": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `is_enabled` | boolean |  |
| `name` | string |  |
| `rate` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Orderry API, this operation is `GET settings/taxes` (base URL `https://api.orderry.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-taxes.md) for the provider-specific parameters and requirements.

