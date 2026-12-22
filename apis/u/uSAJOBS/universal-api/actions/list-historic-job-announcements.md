# USAJOBS: List Historic Job Announcements

Retrieves historic job announcements from USAJOBS.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSAJOBS/actions/list-historic-job-announcements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USAJOBS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSAJOBS/actions/list-historic-job-announcements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSAJOBS/actions/list-historic-job-announcements/run', {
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
| `hiringAgencyCodes` | string | no | Agency code in which the position is located. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native USAJOBS API returns.

## Native endpoint

Through the native USAJOBS API, this operation is `GET /api/historicjoa` (base URL `https://data.usajobs.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-historic-job-announcements.md) for the provider-specific parameters and requirements.

