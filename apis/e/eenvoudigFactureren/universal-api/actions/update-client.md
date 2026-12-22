# EenvoudigFactureren: Update Client

Updates an existing client in EenvoudigFactureren.

```
POST https://connect.mindcloud.co/v2/universal/apps/eenvoudigFactureren/actions/update-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EenvoudigFactureren `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eenvoudigFactureren/actions/update-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "client_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eenvoudigFactureren/actions/update-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "client_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `client_id` | string | yes | EenvoudigFactureren client ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "client_id": 1,
      "country": "string",
      "email_address": "ava@example.com",
      "last_activity": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "number": "string",
      "phone_number": "string",
      "postal_code": "string",
      "state": "string",
      "street": "string",
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `client_id` | number |  |
| `country` | string |  |
| `email_address` | string |  |
| `last_activity` | date |  |
| `name` | string |  |
| `number` | string |  |
| `phone_number` | string |  |
| `postal_code` | string |  |
| `state` | string |  |
| `street` | string |  |
| `uri` | string |  |

## Native endpoint

Through the native EenvoudigFactureren API, this operation is `PUT /clients/:client_id` (base URL `https://eenvoudigfactureren.be/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-client.md) for the provider-specific parameters and requirements.

