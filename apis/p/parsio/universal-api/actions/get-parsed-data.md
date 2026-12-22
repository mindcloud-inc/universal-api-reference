# Parsio: Get Parsed Data



```
POST https://connect.mindcloud.co/v2/universal/apps/parsio/actions/get-parsed-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parsio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parsio/actions/get-parsed-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mailboxId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parsio/actions/get-parsed-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mailboxId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mailboxId` | string | yes | Parsio mailbox ID. |
| `page` | number | no | Page number. |
| `from` | date | no | Start date in YYYY-MM-DD format. |
| `to` | date | no | End date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "docIds": [
        "string"
      ],
      "docs": [
        {}
      ],
      "hasNextPage": true,
      "hasPrevPage": true,
      "limit": 1,
      "page": 1,
      "pagingCounter": 1,
      "totalDocs": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `docIds` | array<string> | Parsed document IDs. |
| `docs` | array<object> | Parsed document rows. |
| `hasNextPage` | boolean | Whether a next page exists. |
| `hasPrevPage` | boolean | Whether a previous page exists. |
| `limit` | number | Page size. |
| `page` | number | Current page number. |
| `pagingCounter` | number | Paging counter. |
| `totalDocs` | number | Total parsed document count. |
| `totalPages` | number | Total page count. |

## Native endpoint

Through the native Parsio API, this operation is `GET /mailboxes/:mailbox_id/parsed` (base URL `https://api.parsio.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-parsed-data.md) for the provider-specific parameters and requirements.

