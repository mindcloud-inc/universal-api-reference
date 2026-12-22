# ServiceTitan: Update Employee

Updates an existing employee in ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-employee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-employee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-employee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customFields[].typeId` | number | no |  |
| `name` | string | yes |  |
| `customFields[].name` | string | no |  |
| `mobilePhoneNumber` | string | no |  |
| `customFields[].value` | string | no |  |
| `phoneNumber` | string | no |  |
| `email` | string | no |  |
| `login` | string | no |  |
| `password` | string | no |  |
| `businessUnitId` | number | no |  |
| `roleId` | number | no |  |
| `positions[]` | array<string> | no |  |
| `aadUserId` | string | no |  |
| `customFields[]` | array | no |  |
| `id` | string | no |  |
| `accountLocked` | boolean | no | Whether the Employee account is locked. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ServiceTitan API returns.

## Native endpoint

Through the native ServiceTitan API, this operation is `PATCH settings/v2/tenant/{{credentials.tenant}}/employees/:id` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-employee.md) for the provider-specific parameters and requirements.

