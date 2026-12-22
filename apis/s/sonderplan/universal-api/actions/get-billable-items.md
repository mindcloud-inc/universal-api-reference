# Sonderplan: Get Billable Items



```
POST https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-billable-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sonderplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-billable-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-billable-items/run', {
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
      "buyCost": 1,
      "created": 1,
      "createdId": 1,
      "currency": "string",
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "sellCost": 1,
      "unitName": "Ava Chen",
      "updated": 1,
      "updatedId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `buyCost` | number |  |
| `created` | number |  |
| `createdId` | number |  |
| `currency` | string |  |
| `description` | string |  |
| `id` | number |  |
| `name` | string |  |
| `sellCost` | number |  |
| `unitName` | string |  |
| `updated` | number |  |
| `updatedId` | number |  |

## Native endpoint

Through the native Sonderplan API, this operation is `GET /billable-item` (base URL `https://api.sonderplan.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-billable-items.md) for the provider-specific parameters and requirements.

