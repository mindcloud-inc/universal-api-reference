# ServiceTitan: List Gross Pay Items

Retrieves gross pay items from ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-gross-pay-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-gross-pay-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-gross-pay-items/run', {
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
| `employeeId` | number | no |  |
| `sort` | string | no |  |
| `payrollIds` | string | no |  |
| `pageSize` | number | no |  |
| `dateOnOrAfter` | string | no |  |
| `dateOnOrBefore` | string | no |  |
| `createdOnOrAfter` | string | no |  |
| `createdBefore` | string | no |  |
| `modifiedOnOrAfter` | string | no |  |
| `modifiedOnOrBefore` | string | no |  |
| `modifiedBefore` | string | no |  |
| `employeeType` | list | no | Return pay items for technicians or for office employees. ServiceTitan returns technician pay items when this is not set. One of: `Employee`, `Technician`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ServiceTitan API returns.

## Native endpoint

Through the native ServiceTitan API, this operation is `GET payroll/v2/tenant/{{credentials.tenant}}/gross-pay-items` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-gross-pay-items.md) for the provider-specific parameters and requirements.

