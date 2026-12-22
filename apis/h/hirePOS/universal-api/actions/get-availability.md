# HirePOS: Get Availability

Retrieves item availability from HirePOS for a date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/get-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HirePOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/get-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateFrom": "2026-05-07T12:00:00.000Z",
    "dateTo": "2026-05-07T12:00:00.000Z",
    "items[]": [
      {}
    ],
    "items[].websiteCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/get-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateFrom": "2026-05-07T12:00:00.000Z",
      "dateTo": "2026-05-07T12:00:00.000Z",
      "items[]": [{}],
      "items[].websiteCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | date | yes | Start of the requested availability window. |
| `dateTo` | date | yes | End of the requested availability window. |
| `items[]` | array<object> | yes | Array of website-code items to check for availability. |
| `items[].websiteCode` | string | yes | Website code for one item in the availability request. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `branchId` | number | no | Optional branch ID for accounts using the Branches module. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native HirePOS API returns.

## Native endpoint

Through the native HirePOS API, this operation is `GET /Availability` (base URL `https://api.hirepos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-availability.md) for the provider-specific parameters and requirements.

