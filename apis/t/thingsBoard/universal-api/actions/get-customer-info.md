# ThingsBoard: Get Customer Info

Retrieves customer info from ThingsBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-customer-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-customer-info/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-customer-info/run', {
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
| `customerId` | string | yes | The ThingsBoard customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "country": "string",
      "createdTime": 1,
      "email": "ava@example.com",
      "id": {
        "entityType": "string",
        "id": "string"
      },
      "phone": "string",
      "tenantId": {
        "id": "string"
      },
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `country` | string |  |
| `createdTime` | number |  |
| `email` | string |  |
| `id.entityType` | string |  |
| `id.id` | string |  |
| `phone` | string |  |
| `tenantId.id` | string |  |
| `title` | string |  |

## Native endpoint

Through the native ThingsBoard API, this operation is `GET /customer/info/:customerId` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-info.md) for the provider-specific parameters and requirements.

