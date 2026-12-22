# ServiceTitan: Get Appointments



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-appointments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-appointments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-appointments/run', {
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
| `createdBefore` | string | no |  |
| `createdOnOrAfter` | string | no |  |
| `customerId` | number | no |  |
| `includeTotal` | boolean | no |  |
| `jobId` | number | no |  |
| `modifiedBefore` | string | no |  |
| `modifiedOnOrAfter` | string | no |  |
| `number` | string | no |  |
| `projectId` | number | no |  |
| `sort` | string | no |  |
| `startsBefore` | string | no |  |
| `startsOnOrAfter` | string | no |  |
| `status` | string | no | Example: `Scheduled`. |
| `technicianId` | number | no |  |
| `unused` | boolean | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ServiceTitan API returns.

## Native endpoint

Through the native ServiceTitan API, this operation is `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/appointments/` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-appointments.md) for the provider-specific parameters and requirements.

