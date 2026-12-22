# InstantCard: Check Print Job Balance

Retrieves whether an InstantCard print job is covered by available funds.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/check-print-job-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InstantCard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/check-print-job-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "20003827",
    "id": "1614262"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/check-print-job-balance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "20003827",
      "id": "1614262"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | number | yes | Organization ID from your InstantCard account. Example: `20003827`. |
| `id` | number | yes | ID of the print job to check. Example: `1614262`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native InstantCard API returns.

## Native endpoint

Through the native InstantCard API, this operation is `GET /api/v2/organizations/:organizationId/print_jobs/:id/check_balance` (base URL `https://core.instantcard.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-print-job-balance.md) for the provider-specific parameters and requirements.

