# Teachlr Organizations: Get User By Identifier With Certificates



```
POST https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/get-user-by-identifier-with-certificates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teachlr Organizations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/get-user-by-identifier-with-certificates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/get-user-by-identifier-with-certificates/run', {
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
| `employeeNumber` | string | no | Teachlr employee number of the user to retrieve. |
| `externalId` | string | no | Teachlr external ID of the user to retrieve. |
| `alternativeId` | string | no | Teachlr alternative ID of the user to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alternative_id": "string",
      "certificates": [
        {}
      ],
      "created_at": "string",
      "email": "ava@example.com",
      "employee_number": "string",
      "external_id": "string",
      "groups": [
        {}
      ],
      "id": 1,
      "language": "string",
      "last_name": "Chen",
      "learning": [
        {}
      ],
      "name": "Ava Chen",
      "organization_id": 1,
      "picture": {},
      "register_type": "string",
      "subscriber": true,
      "teaching": [
        {}
      ],
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alternative_id` | string |  |
| `certificates` | array<object> |  |
| `created_at` | string |  |
| `email` | string |  |
| `employee_number` | string |  |
| `external_id` | string |  |
| `groups` | array<object> |  |
| `id` | number |  |
| `language` | string |  |
| `last_name` | string |  |
| `learning` | array<object> |  |
| `name` | string |  |
| `organization_id` | number |  |
| `picture` | object |  |
| `register_type` | string |  |
| `subscriber` | boolean |  |
| `teaching` | array<object> |  |
| `username` | string |  |

## Native endpoint

Through the native Teachlr Organizations API, this operation is `GET /users/query` (base URL `https://api.teachlr.com/mindcloudteachlr337933/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-by-identifier-with-certificates.md) for the provider-specific parameters and requirements.

