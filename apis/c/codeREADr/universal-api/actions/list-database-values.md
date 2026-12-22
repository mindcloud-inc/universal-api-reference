# CodeREADr: List Database Values

Retrieves values from a validation database in CodeREADr.

```
POST https://connect.mindcloud.co/v2/universal/apps/codeREADr/actions/list-database-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CodeREADr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeREADr/actions/list-database-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "1347442"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeREADr/actions/list-database-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "1347442"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | Database to search. Example: `1347442`. |
| `value` | string | no | Exact barcode value match. Example: `ABC123`. |
| `valueLike` | string | no | Partial barcode value match. Example: `ABC`. |
| `response` | string | no | Exact response text match. Example: `Checked in`. |
| `responseLike` | string | no | Partial response text match. Example: `Checked`. |
| `validity` | string | no | Filter by valid (1) or invalid (0). Example: `1`. |
| `limit` | string | no | Maximum number of results to return. Example: `50`. |
| `offset` | string | no | Result offset when limit is provided. Example: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_declaration": {
        "_attributes": {
          "encoding": "string",
          "version": "string"
        }
      },
      "xml": {
        "count": {
          "_text": "string"
        },
        "status": {
          "_text": "string"
        },
        "totalCount": {
          "_text": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_declaration._attributes.encoding` | string |  |
| `_declaration._attributes.version` | string |  |
| `xml.count._text` | string |  |
| `xml.status._text` | string |  |
| `xml.totalCount._text` | string |  |

## Native endpoint

Through the native CodeREADr API, this operation is `POST /api/` (base URL `https://api.codereadr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-database-values.md) for the provider-specific parameters and requirements.

