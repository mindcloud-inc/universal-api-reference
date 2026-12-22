# Priority: List Quotation Documents

Retrieves quotation documents from Priority.

```
POST https://connect.mindcloud.co/v2/universal/apps/priority/actions/list-quotation-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/list-quotation-documents/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priority/actions/list-quotation-documents/run', {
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
      "ACTIVEFLAG": "string",
      "CUSTNAME": "Ava Chen",
      "DOCNO": "string",
      "STARTDATE": "2026-05-07T12:00:00.000Z",
      "TYPE": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ACTIVEFLAG` | string |  |
| `CUSTNAME` | string |  |
| `DOCNO` | string |  |
| `STARTDATE` | date |  |
| `TYPE` | string |  |

## Native endpoint

Through the native Priority API, this operation is `GET /DOCUMENTS_Q` (base URL `https://t.eu.priority-connect.online/odata/Priority/tabbtd38.ini/usdemo`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-quotation-documents.md) for the provider-specific parameters and requirements.

