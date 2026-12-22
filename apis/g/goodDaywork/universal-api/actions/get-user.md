# GoodDay.work: Get User

Retrieves a single user from GoodDay.work.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoodDay.work `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "Hn7mvN"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "Hn7mvN"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | GoodDay user ID. Default: `Hn7mvN`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyRole": 1,
      "departmentId": "string",
      "id": "string",
      "isAdmin": true,
      "momentCreated": "string",
      "name": "Ava Chen",
      "phoneNumber": "string",
      "primaryEmail": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyRole` | number | Company role value. |
| `departmentId` | string | Department ID. |
| `id` | string | User ID. |
| `isAdmin` | boolean | Whether the user is an administrator. |
| `momentCreated` | string | Creation timestamp. |
| `name` | string | User full name. |
| `phoneNumber` | string | Phone number. |
| `primaryEmail` | string | Primary email address. |

## Native endpoint

Through the native GoodDay.work API, this operation is `GET /user/:userId` (base URL `https://api.goodday.work/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

