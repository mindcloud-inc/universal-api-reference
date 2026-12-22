# Fleetworthy: Search Regulated Documents



```
POST https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/search-regulated-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fleetworthy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/search-regulated-documents/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/search-regulated-documents/run', {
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
| `searchText` | string | no | Text used to search regulated documents. |
| `clientId` | string | no | The Fleetworthy client UUID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `advancedFilter` | object | no | Optional regulated-document filter object containing document type, status, person, date, activity, archive, Canadian, or category filters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documentDate": "2026-05-07T12:00:00.000Z",
      "expirationDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isActive": true,
      "personId": "string",
      "regulatedDocumentStatusId": "string",
      "regulatedDocumentTypeId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documentDate` | date | Document date. |
| `expirationDate` | date | Document expiration date. |
| `id` | string | Regulated document identifier. |
| `isActive` | boolean | Whether the document is active. |
| `personId` | string | Owning Fleetworthy person identifier. |
| `regulatedDocumentStatusId` | string | Regulated document status identifier. |
| `regulatedDocumentTypeId` | string | Regulated document type identifier. |

## Native endpoint

Through the native Fleetworthy API, this operation is `POST /people-bulk/regulated-documents/search` (base URL `https://apis.fleetworthy.com/compliance-api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-regulated-documents.md) for the provider-specific parameters and requirements.

