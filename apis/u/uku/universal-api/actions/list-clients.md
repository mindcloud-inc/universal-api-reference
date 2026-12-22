# Uku: List Clients

Retrieves clients from Uku.

```
POST https://connect.mindcloud.co/v2/universal/apps/uku/actions/list-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uku `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uku/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uku/actions/list-clients/run', {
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
      "account_id": 1,
      "address_country_code": "string",
      "billing_settings": {},
      "client_initials": "string",
      "contacts": [
        {}
      ],
      "created_at": "string",
      "default_person_id": 1,
      "fields": {},
      "groups": [
        {}
      ],
      "id": 1,
      "locale_code": "string",
      "name": "Ava Chen",
      "status": "string",
      "type": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | number |  |
| `address_country_code` | string |  |
| `billing_settings` | object |  |
| `client_initials` | string |  |
| `contacts` | array<object> |  |
| `created_at` | string |  |
| `default_person_id` | number |  |
| `fields` | object |  |
| `groups` | array<object> |  |
| `id` | number |  |
| `locale_code` | string |  |
| `name` | string |  |
| `status` | string |  |
| `type` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Uku API, this operation is `GET /clients` (base URL `https://app.getuku.com/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-clients.md) for the provider-specific parameters and requirements.

