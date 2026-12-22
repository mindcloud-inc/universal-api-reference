# Channex: Get Restrictions

Retrieves rate plan restrictions from Channex.

```
POST https://connect.mindcloud.co/v2/universal/apps/channex/actions/get-restrictions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channex/actions/get-restrictions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "propertyId": "string",
    "dateFrom": "2026-05-07T12:00:00.000Z",
    "dateTo": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channex/actions/get-restrictions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "propertyId": "string",
      "dateFrom": "2026-05-07T12:00:00.000Z",
      "dateTo": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `propertyId` | string | yes | Property UUID used to scope the restrictions query. |
| `dateFrom` | date | yes | Start date in YYYY-MM-DD format. |
| `dateTo` | date | yes | End date in YYYY-MM-DD format. |
| `restrictions` | string | no | Restriction selector such as rate, stop_sell, min_stay_arrival, or max_stay. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Channex API returns.

## Native endpoint

Through the native Channex API, this operation is `GET /restrictions` (base URL `https://staging.channex.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-restrictions.md) for the provider-specific parameters and requirements.

