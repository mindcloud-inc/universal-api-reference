# CrowdPower: Get Customer Pages

Retrieves pages for a customer in CrowdPower.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customer-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CrowdPower `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customer-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customer-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | Customer identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "created_at": 1,
      "first_visited_at": 1,
      "id": "string",
      "last_visited_at": 1,
      "title": "string",
      "updated_at": 1,
      "url": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `created_at` | number |  |
| `first_visited_at` | number |  |
| `id` | string |  |
| `last_visited_at` | number |  |
| `title` | string |  |
| `updated_at` | number |  |
| `url` | object |  |

## Native endpoint

Through the native CrowdPower API, this operation is `GET customers/:customer_id/pages` (base URL `https://api.crowdpower.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-pages.md) for the provider-specific parameters and requirements.

