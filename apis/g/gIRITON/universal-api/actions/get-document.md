# GIRITON: Get Document

Retrieves a specific document from GIRITON.

```
POST https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GIRITON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | Document ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agendaId": "string",
      "createdOn": "string",
      "description": "string",
      "entryTimestamp": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "mediaType": "string",
      "name": "Ava Chen",
      "owner": {},
      "recordId": "string",
      "signature": {},
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agendaId` | string | Agenda ID. |
| `createdOn` | string | Document creation date. |
| `description` | string | Document description. |
| `entryTimestamp` | date | Document entry timestamp. |
| `id` | string | Document ID. |
| `mediaType` | string | Document media type. |
| `name` | string | Document name. |
| `owner` | object | Document owner. |
| `recordId` | string | Agenda record ID. |
| `signature` | object | Document signature details. |
| `size` | number | Document size in bytes. |

## Native endpoint

Through the native GIRITON API, this operation is `GET /documents/:documentId` (base URL `https://rest.giriton.com/system/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document.md) for the provider-specific parameters and requirements.

