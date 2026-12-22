# Housecall Pro: List Leads



```
POST https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/list-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Housecall Pro `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/list-leads/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/list-leads/run', {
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
| `customerId` | string | no | Filters leads by a single customer ID (string) |
| `status` | list | no | Filters leads by status One of: `lost`, `open`, `won`. |
| `leadSource[]` | array<string> | no | Filters leads by a single lead_source |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeeIds[]` | array<string> | no | Filters leads by a list of employee IDs (string) |
| `tagIds[]` | array<string> | no | Filters leads by a list of tags |
| `locationIds[]` | array<string> | no | IDs of locations to pull from. Ignored when X-Company-Id is set. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "assignedEmployee": {},
      "companyId": "string",
      "companyName": "Ava Chen",
      "conversions": [
        {}
      ],
      "customer": {},
      "id": "string",
      "leadSource": "string",
      "lostAt": "2026-05-07T12:00:00.000Z",
      "number": 1,
      "pipelineStatus": "string",
      "status": "string",
      "tags": [
        "string"
      ],
      "totalAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object | Lead address details. |
| `assignedEmployee` | object | Assigned employee. |
| `companyId` | string | Company ID. |
| `companyName` | string | Company name. |
| `conversions` | array<object> | Lead conversions. |
| `customer` | object | Customer attached to the lead. |
| `id` | string | Lead ID. |
| `leadSource` | string | Lead source. |
| `lostAt` | date | Timestamp when the lead was marked lost. |
| `number` | number | Lead number. |
| `pipelineStatus` | string | Pipeline status. |
| `status` | string | Lead status. |
| `tags` | array<string> | Lead tags. |
| `totalAmount` | number | Lead total amount. |

## Native endpoint

Through the native Housecall Pro API, this operation is `GET /leads` (base URL `https://api.housecallpro.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-leads.md) for the provider-specific parameters and requirements.

