# Priority: Get Quotation Document

Retrieves a quotation document from Priority.

```
POST https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-quotation-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-quotation-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docNo": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-quotation-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docNo": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docNo` | string | yes | Priority document number key. |
| `type` | string | yes | Priority document type key. |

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

Through the native Priority API, this operation is `GET /DOCUMENTS_Q(DOCNO=':docNo',TYPE=':type')` (base URL `https://t.eu.priority-connect.online/odata/Priority/tabbtd38.ini/usdemo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-quotation-document.md) for the provider-specific parameters and requirements.

