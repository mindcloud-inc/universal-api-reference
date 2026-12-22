# Grand Avenue Software: Get User

Retrieves a user from Grand Avenue Software by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/grandAvenueSoftware/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grand Avenue Software `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grandAvenueSoftware/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grandAvenueSoftware/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `Select` | list<string> | no | Accepts multiple values as an array. |
| `expand` | list<string> | no | Accepts multiple values as an array. |
| `id` | number | yes | Example: `123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountType": "string",
      "active": "string",
      "apiVersion": 1,
      "createdDate": "string",
      "departmentDisplay": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "updatedTimestamp": "2026-05-07T12:00:00.000Z",
      "userID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountType` | string |  |
| `active` | string |  |
| `apiVersion` | number |  |
| `createdDate` | string |  |
| `departmentDisplay` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `updatedTimestamp` | date |  |
| `userID` | string |  |

## Native endpoint

Through the native Grand Avenue Software API, this operation is `GET /Users/:id` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

