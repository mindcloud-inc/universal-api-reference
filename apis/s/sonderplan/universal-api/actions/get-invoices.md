# Sonderplan: Get Invoices



```
POST https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sonderplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-invoices/run', {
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
      "client": {},
      "date": 1,
      "dateTimeIso": "string",
      "dueDate": 1,
      "id": 1,
      "number": "string",
      "prefix": "string",
      "project": {},
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client` | object |  |
| `date` | number |  |
| `dateTimeIso` | string |  |
| `dueDate` | number |  |
| `id` | number |  |
| `number` | string |  |
| `prefix` | string |  |
| `project` | object |  |
| `status` | string |  |
| `total` | number |  |

## Native endpoint

Through the native Sonderplan API, this operation is `GET /invoice` (base URL `https://api.sonderplan.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoices.md) for the provider-specific parameters and requirements.

