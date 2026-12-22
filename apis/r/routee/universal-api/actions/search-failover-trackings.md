# Routee: Search failover trackings

Searches Routee for failover tracking records.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/search-failover-trackings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/search-failover-trackings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fieldName": "Ava Chen",
    "searchTerm": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/search-failover-trackings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fieldName": "Ava Chen",
      "searchTerm": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateStart` | string | no | Start of the time range (e.g. 2025-05-05T15:00Z). |
| `dateEnd` | string | no | End of the time range (e.g. 2025-07-25T19:00Z) |
| `size` | number | no | Page size. Default: 10. Must be ≥ 1. |
| `fieldName` | string | yes | Field to filter on. Values: type, to, status, terminationChannel |
| `searchOperator` | string | no | Operator. Default: **is**. Values: **is**, **is_not**; for **to** also **contains**, **starts_with**, **ends_with**. Case-insensitive. |
| `searchTerm` | string | yes | Value to compare. For **type** / **terminationChannel**: **Sms**, **Viber**, **Voice**. For **status**: **Queued**, **Succeeded**, **Failed**, **InProgress**. For **to**: any string. |
| `page` | number | no | Page index (0-based). Default: 0. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Routee API returns.

## Native endpoint

Through the native Routee API, this operation is `POST /failover/tracking` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-failover-trackings.md) for the provider-specific parameters and requirements.

