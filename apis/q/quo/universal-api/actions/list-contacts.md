# Quo: List Contacts

Retrieves all contacts from Quo.

```
POST https://connect.mindcloud.co/v2/universal/apps/quo/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quo/actions/list-contacts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quo/actions/list-contacts/run', {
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
| `externalIds[]` | array<string> | no |  |
| `sources[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "createdByUserId": "string",
      "defaultFields": {
        "company": "string",
        "emails": [
          {
            "id": "ava@example.com",
            "name": "ava@example.com",
            "value": "ava@example.com"
          }
        ],
        "firstName": "Ava",
        "lastName": "Chen",
        "phoneNumbers": [
          {
            "id": "string",
            "name": "Ava Chen",
            "value": "string"
          }
        ],
        "role": "string"
      },
      "externalId": {},
      "id": "string",
      "source": {},
      "sourceUrl": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `createdByUserId` | string |  |
| `defaultFields.company` | string |  |
| `defaultFields.emails[].id` | string |  |
| `defaultFields.emails[].name` | string |  |
| `defaultFields.emails[].value` | string |  |
| `defaultFields.firstName` | string |  |
| `defaultFields.lastName` | string |  |
| `defaultFields.phoneNumbers[].id` | string |  |
| `defaultFields.phoneNumbers[].name` | string |  |
| `defaultFields.phoneNumbers[].value` | string |  |
| `defaultFields.role` | string |  |
| `externalId` | object |  |
| `id` | string |  |
| `source` | object |  |
| `sourceUrl` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Quo API, this operation is `GET /contacts` (base URL `https://api.openphone.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

