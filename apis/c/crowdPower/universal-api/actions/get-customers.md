# CrowdPower: Get Customers

Retrieves customers from CrowdPower.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CrowdPower `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customers/run', {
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
| `q` | string | no | Search query for customers. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "charge_summary": {},
      "color": "string",
      "created_at": 1,
      "custom_attributes": [
        {}
      ],
      "device": {},
      "email": "ava@example.com",
      "first_name": "Ava",
      "has_push_notifications": true,
      "id": "string",
      "initials": "string",
      "last_name": "Chen",
      "link": "https://example.com",
      "location": {},
      "name": "Ava Chen",
      "notes": "string",
      "phone": "string",
      "project_id": "string",
      "session": {},
      "stripe": [
        {}
      ],
      "updated_at": 1,
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `charge_summary` | object |  |
| `color` | string |  |
| `created_at` | number |  |
| `custom_attributes` | array<object> |  |
| `device` | object |  |
| `email` | string |  |
| `first_name` | string |  |
| `has_push_notifications` | boolean |  |
| `id` | string |  |
| `initials` | string |  |
| `last_name` | string |  |
| `link` | string |  |
| `location` | object |  |
| `name` | string |  |
| `notes` | string |  |
| `phone` | string |  |
| `project_id` | string |  |
| `session` | object |  |
| `stripe` | array<object> |  |
| `updated_at` | number |  |
| `user_id` | string |  |

## Native endpoint

Through the native CrowdPower API, this operation is `GET projects/{{credentials.projectId}}/customers` (base URL `https://api.crowdpower.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customers.md) for the provider-specific parameters and requirements.

