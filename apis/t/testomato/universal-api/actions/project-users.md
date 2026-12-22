# Testomato: Project users

Retrieves project users from Testomato.

```
POST https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testomato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canBeRemoved": true,
      "confirmed": true,
      "email": "ava@example.com",
      "id": 1,
      "isPayer": true,
      "notificationDelay": 1,
      "reportPeriod": "string",
      "role": {},
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canBeRemoved` | boolean |  |
| `confirmed` | boolean |  |
| `email` | string |  |
| `id` | number |  |
| `isPayer` | boolean |  |
| `notificationDelay` | number |  |
| `reportPeriod` | string |  |
| `role` | object |  |
| `timezone` | string |  |

## Native endpoint

Through the native Testomato API, this operation is `GET /project/:id/users` (base URL `https://testomato.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/project-users.md) for the provider-specific parameters and requirements.

