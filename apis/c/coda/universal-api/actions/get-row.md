# Coda: Get Row

Retrieves row details from a Coda table.

```
POST https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-row/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-row/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableIdOrName": "Ava Chen",
    "rowIdOrName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-row/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "tableIdOrName": "Ava Chen",
      "rowIdOrName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | list | yes |  |
| `tableIdOrName` | list | yes |  |
| `rowIdOrName` | list | yes |  |
| `useColumnNames` | boolean | no |  |
| `valueFormat` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browserLink": "https://example.com",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "href": "string",
      "id": "string",
      "index": 1,
      "name": "Ava Chen",
      "parent": {
        "browserLink": "https://example.com",
        "href": "string",
        "id": "string",
        "name": "Ava Chen",
        "tableType": "string",
        "type": "string"
      },
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "values": {
        "c55Iwr0eDv": "string",
        "cBdDpeDrw2T": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browserLink` | string |  |
| `createdAt` | date |  |
| `href` | string |  |
| `id` | string |  |
| `index` | number |  |
| `name` | string |  |
| `parent.browserLink` | string |  |
| `parent.href` | string |  |
| `parent.id` | string |  |
| `parent.name` | string |  |
| `parent.tableType` | string |  |
| `parent.type` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `values.c55Iwr0eDv` | string |  |
| `values.cBdDpeDrw2T` | date |  |

## Native endpoint

Through the native Coda API, this operation is `GET /docs/:docId/tables/:tableIdOrName/rows/:rowIdOrName` (base URL `https://coda.io/apis/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-row.md) for the provider-specific parameters and requirements.

