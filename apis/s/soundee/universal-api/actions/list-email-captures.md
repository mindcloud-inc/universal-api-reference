# Soundee: List Email Captures

Retrieves captured email records from Soundee.

```
POST https://connect.mindcloud.co/v2/universal/apps/soundee/actions/list-email-captures/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Soundee `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/soundee/actions/list-email-captures/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/soundee/actions/list-email-captures/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listType` | string | no | Filter email captures by source type. |
| `search` | string | no | Search captures by email, first name, last name, or phone. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": 1,
      "email": "ava@example.com",
      "event": {},
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "ip": "string",
      "isCustomer": 1,
      "lastName": "Chen",
      "parameters": {},
      "phone": "string",
      "store": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | number |  |
| `email` | string |  |
| `event` | object |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `ip` | string |  |
| `isCustomer` | number |  |
| `lastName` | string |  |
| `parameters` | object |  |
| `phone` | string |  |
| `store` | object |  |

## Native endpoint

Through the native Soundee API, this operation is `GET /email-captures` (base URL `https://api.soundee.com/me`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-email-captures.md) for the provider-specific parameters and requirements.

