# DeskTime: List Company Employees

Retrieves company employees from DeskTime for a day or month.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/list-company-employees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeskTime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/list-company-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/list-company-employees/run', {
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
| `date` | string | no | Date in YYYY-MM-DD format. Example: `2026-03-24`. |
| `period` | string | no | Tracking period. One of: `0`, `1`. Default: `day`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "__request_time": "string",
      "employees": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `__request_time` | string |  |
| `employees` | object |  |

## Native endpoint

Through the native DeskTime API, this operation is `GET /employees` (base URL `https://desktime.com/api/v2/json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-employees.md) for the provider-specific parameters and requirements.

