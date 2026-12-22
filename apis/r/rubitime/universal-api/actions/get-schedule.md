# Rubitime: Get Schedule

Retrieves booking dates and times from Rubitime.

```
POST https://connect.mindcloud.co/v2/universal/apps/rubitime/actions/get-schedule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rubitime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rubitime/actions/get-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "branchId": 1,
    "cooperatorId": 1,
    "serviceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rubitime/actions/get-schedule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "branchId": 1,
      "cooperatorId": 1,
      "serviceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `branchId` | number | yes | Rubitime branch ID. |
| `cooperatorId` | number | yes | Rubitime employee/cooperator ID. |
| `serviceId` | number | yes | Rubitime service ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `onlyAvailable` | number | no | Use 1 to return only available slots or 0 to return only occupied slots. Omit to return all slots. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rubitime API returns.

## Native endpoint

Through the native Rubitime API, this operation is `POST /get-schedule` (base URL `https://rubitime.ru/api2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schedule.md) for the provider-specific parameters and requirements.

