# Recommand: List Companies

Retrieves company records from the Recommand API.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/list-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/list-companies/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/list-companies/run', {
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
| `enterprisenumber` | string | no | enterpriseNumber parameter. |
| `vatnumber` | string | no | vatNumber parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companies": [
        {
          "address": "string",
          "city": "string",
          "country": "string",
          "createdAt": "string",
          "email": "ava@example.com",
          "enterpriseNumber": "string",
          "enterpriseNumberScheme": "string",
          "id": "string",
          "isSmpRecipient": true,
          "isVerified": true,
          "name": "Ava Chen",
          "phone": "string",
          "postalCode": "string",
          "teamId": "string",
          "updatedAt": "string",
          "vatNumber": "string"
        }
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companies` | array<object> |  |
| `companies[].address` | string |  |
| `companies[].city` | string |  |
| `companies[].country` | string |  |
| `companies[].createdAt` | string |  |
| `companies[].email` | string |  |
| `companies[].enterpriseNumber` | string |  |
| `companies[].enterpriseNumberScheme` | string |  |
| `companies[].id` | string |  |
| `companies[].isSmpRecipient` | boolean |  |
| `companies[].isVerified` | boolean |  |
| `companies[].name` | string |  |
| `companies[].phone` | string |  |
| `companies[].postalCode` | string |  |
| `companies[].teamId` | string |  |
| `companies[].updatedAt` | string |  |
| `companies[].vatNumber` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Recommand API, this operation is `GET /api/v1/companies` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-companies.md) for the provider-specific parameters and requirements.

