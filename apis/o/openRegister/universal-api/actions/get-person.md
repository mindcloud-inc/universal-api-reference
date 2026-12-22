# OpenRegister: Get Person

Retrieves person information from OpenRegister by person ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenRegister `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personId": "person_id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "personId": "person_id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `personId` | string | yes | Unique person identifier. Example: `person_id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "date_of_birth": "2026-05-07T12:00:00.000Z",
      "first_name": "Ava",
      "id": "string",
      "last_name": "Chen",
      "management_positions": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string | City. |
| `date_of_birth` | date | Date of birth. |
| `first_name` | string | First name. |
| `id` | string | Person ID. |
| `last_name` | string | Last name. |
| `management_positions` | array<object> | Management positions. |

## Native endpoint

Through the native OpenRegister API, this operation is `GET /v1/person/:person_id` (base URL `https://api.openregister.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person.md) for the provider-specific parameters and requirements.

