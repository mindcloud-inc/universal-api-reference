# Kit: Create Subscriber

Creates a new subscriber in Kit.

```
POST https://connect.mindcloud.co/v2/universal/apps/kit/actions/create-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kit/actions/create-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kit/actions/create-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailAddress` | string | yes | Email address for the subscriber to create. |
| `state` | list<string> | no | Initial subscriber state. One of: `active`, `bounced`, `cancelled`, `complained`, `inactive`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "subscriber": {
        "created_at": "2026-05-07T12:00:00.000Z",
        "email_address": "ava@example.com",
        "fields": {},
        "first_name": "Ava",
        "id": 1,
        "state": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `subscriber` | object |  |
| `subscriber.created_at` | date |  |
| `subscriber.email_address` | string |  |
| `subscriber.fields` | object |  |
| `subscriber.first_name` | string |  |
| `subscriber.id` | number |  |
| `subscriber.state` | string |  |

## Native endpoint

Through the native Kit API, this operation is `POST /subscribers` (base URL `https://api.kit.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-subscriber.md) for the provider-specific parameters and requirements.

