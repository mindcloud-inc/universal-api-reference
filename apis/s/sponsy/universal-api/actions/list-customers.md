# Sponsy: List Customers

Retrieves customers from Sponsy.

```
POST https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/list-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sponsy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/list-customers/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "allowPortalReports": true,
      "archivedAt": "2026-05-07T12:00:00.000Z",
      "contacts": [
        {}
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "includeInMetrics": true,
      "name": "Ava Chen",
      "portalId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowPortalReports` | boolean | Whether portal reporting is enabled. |
| `archivedAt` | date | Archive timestamp when present. |
| `contacts` | array<object> | Primary and additional customer contacts. |
| `createdAt` | date | Customer creation timestamp. |
| `id` | string | Sponsy customer ID. |
| `includeInMetrics` | boolean | Whether the customer is included in metrics. |
| `name` | string | Customer name. |
| `portalId` | string | Customer portal ID. |
| `updatedAt` | date | Customer update timestamp. |
| `workspaceId` | string | Workspace ID for the customer. |

## Native endpoint

Through the native Sponsy API, this operation is `GET /v1/customers` (base URL `https://api.getsponsy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customers.md) for the provider-specific parameters and requirements.

