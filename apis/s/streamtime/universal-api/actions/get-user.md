# Streamtime: Get User



```
POST https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Streamtime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "185869"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "185869"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | User ID Example: `185869`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billableRate": 1,
      "branchId": 1,
      "costRate": 1,
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "firstName": "Ava",
      "hoursWorkedFriday": 1,
      "hoursWorkedMonday": 1,
      "hoursWorkedSaturday": 1,
      "hoursWorkedSunday": 1,
      "hoursWorkedThursday": 1,
      "hoursWorkedTuesday": 1,
      "hoursWorkedWednesday": 1,
      "id": 1,
      "lastName": "Chen",
      "phoneNumber": "string",
      "roleId": 1,
      "userStatus": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billableRate` | number | Billable rate |
| `branchId` | number | Branch ID |
| `costRate` | number | Internal cost rate |
| `displayName` | string | Display name |
| `email` | string | User email address |
| `firstName` | string | First name |
| `hoursWorkedFriday` | number | Hours worked Friday |
| `hoursWorkedMonday` | number | Hours worked Monday |
| `hoursWorkedSaturday` | number | Hours worked Saturday |
| `hoursWorkedSunday` | number | Hours worked Sunday |
| `hoursWorkedThursday` | number | Hours worked Thursday |
| `hoursWorkedTuesday` | number | Hours worked Tuesday |
| `hoursWorkedWednesday` | number | Hours worked Wednesday |
| `id` | number | User ID |
| `lastName` | string | Last name |
| `phoneNumber` | string | Primary phone number |
| `roleId` | number | Role ID |
| `userStatus` | object | Current user status |

## Native endpoint

Through the native Streamtime API, this operation is `GET /users/:user_id` (base URL `https://api.streamtime.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

