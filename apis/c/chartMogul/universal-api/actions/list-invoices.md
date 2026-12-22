# ChartMogul: List Invoices

Retrieves invoices from ChartMogul.

```
POST https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChartMogul `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-invoices/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-invoices/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "collectionMethod": "string",
      "currency": "string",
      "customerExternalId": "string",
      "customerUuid": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "disabled": true,
      "disabledAt": "2026-05-07T12:00:00.000Z",
      "disabledBy": "string",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "externalId": "string",
      "status": "string",
      "userCreated": true,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collectionMethod` | string |  |
| `currency` | string |  |
| `customerExternalId` | string |  |
| `customerUuid` | string |  |
| `date` | date |  |
| `disabled` | boolean |  |
| `disabledAt` | date |  |
| `disabledBy` | string |  |
| `dueDate` | date |  |
| `externalId` | string |  |
| `status` | string |  |
| `userCreated` | boolean |  |
| `uuid` | string |  |

## Native endpoint

Through the native ChartMogul API, this operation is `GET /invoices` (base URL `https://api.chartmogul.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-invoices.md) for the provider-specific parameters and requirements.

