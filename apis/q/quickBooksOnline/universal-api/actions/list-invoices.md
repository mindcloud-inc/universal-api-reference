# QuickBooks Online: List Invoices



```
POST https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/list-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickBooks Online `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/list-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "select * from Invoice where Metadata.LastUpdatedTime > '\''2025-01-14T00:00:00.000Z'\'' order by Metadata.LastUpdatedTime DESC"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/list-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "select * from Invoice where Metadata.LastUpdatedTime > '2025-01-14T00:00:00.000Z' order by Metadata.LastUpdatedTime DESC"
    },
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
| `query` | string | yes | Fixed query used to list invoices. Default: `select * from Invoice where Metadata.LastUpdatedTime > '2025-01-14T00:00:00.000Z' order by Metadata.LastUpdatedTime DESC`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "customerRef": {},
      "docNumber": "string",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "emailStatus": "ava@example.com",
      "id": "string",
      "line": [
        {}
      ],
      "metaData": {},
      "syncToken": "string",
      "totalAmt": 1,
      "txnDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number |  |
| `customerRef` | object |  |
| `docNumber` | string |  |
| `dueDate` | date |  |
| `emailStatus` | string |  |
| `id` | string |  |
| `line` | array<object> |  |
| `metaData` | object |  |
| `syncToken` | string |  |
| `totalAmt` | number |  |
| `txnDate` | date |  |

## Native endpoint

Through the native QuickBooks Online API, this operation is `GET /query` (base URL `https://:quickbooksEnvironment/v3/company/:realmId`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-invoices.md) for the provider-specific parameters and requirements.

