# ServiceTitan: Get Employees



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-employees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-employees/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-employees/run', {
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
| `active` | boolean | no |  |
| `name` | string | no |  |
| `ids` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "customFields": [
        {
          "name": "Ava Chen",
          "typeId": 1,
          "value": "string"
        }
      ],
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the employee is active. |
| `customFields` | object | Custom-field object container. |
| `customFields[]` | array<object> | Employee custom fields returned by ServiceTitan. |
| `customFields[].name` | string | Custom-field name. |
| `customFields[].typeId` | number | Custom-field type ID. |
| `customFields[].value` | string | Custom-field value. |
| `email` | string | Employee email address. |
| `id` | number | Employee ID. |
| `name` | string | Employee name. |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET settings/v2/tenant/{{credentials.tenant}}/employees` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-employees.md) for the provider-specific parameters and requirements.

