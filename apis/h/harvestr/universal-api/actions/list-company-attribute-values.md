# Harvestr.io: List Company Attribute Values



```
POST https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-company-attribute-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harvestr.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-company-attribute-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-company-attribute-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
| `id` | string | yes | Unique identifier (id or clientId) |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdBefore` | date | no | Filter items created before this date (ISO 8601 format) |
| `createdAfter` | date | no | Filter items created after this date (ISO 8601 format) |
| `updatedBefore` | date | no | Filter items updated before this date (ISO 8601 format) |
| `updatedAfter` | date | no | Filter items updated after this date (ISO 8601 format) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributeId": "string",
      "booleanValue": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "dateValue": "string",
      "numericValue": 1,
      "ratingValue": 1,
      "textValue": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "urlValue": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributeId` | string | Identifier of the associated attribute |
| `booleanValue` | boolean | Boolean value (for BOOLEAN type attributes) |
| `createdAt` | date | Creation date of the attribute value |
| `dateValue` | string | Date value (for DATE type attributes) |
| `numericValue` | number | Numeric value (for NUMERIC type attributes) |
| `ratingValue` | number | Rating value (for RATING type attributes) |
| `textValue` | string | Text value (for TEXT type attributes) |
| `updatedAt` | date | Last update date of the attribute value |
| `urlValue` | string | URL value (for URL type attributes) |

## Native endpoint

Through the native Harvestr.io API, this operation is `GET /company/{id}/attribute-value` (base URL `https://rest.harvestr.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-company-attribute-values.md) for the provider-specific parameters and requirements.

