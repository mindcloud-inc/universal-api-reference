# Timetonic: Get Book Tables

Retrieves tables for a book from Timetonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-book-tables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-book-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookCode": "table",
    "bookOwner": "mindcloud"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-book-tables/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookCode": "table",
      "bookOwner": "mindcloud"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookCode` | string | yes | Book code to inspect. Default: `table`. |
| `bookOwner` | string | yes | Book owner to inspect. Default: `mindcloud`. |
| `format` | string | no | Optional response format. Use android to include detailed table metadata. Default: `android`. |
| `includeFields` | string | no | Optional flag to include field metadata. Default: `true`. |
| `includeEnums` | string | no | Optional flag to include field enum metadata. Default: `true`. |
| `getRowIds` | string | no | Optional flag to include view-to-row associations when using android format with field metadata. Default: `true`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `externViews` | string | no | Optional flag to include external views. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookTables": [
        {}
      ],
      "createdVNB": "string",
      "req": "string",
      "sstamp": 1,
      "status": "string",
      "tabs": [
        {}
      ],
      "transactionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookTables` | array<object> | Tables returned for the selected book. |
| `createdVNB` | string | TimeTonic backend version string. |
| `req` | string | Echoed provider request name. |
| `sstamp` | number | Provider sync stamp for the response. |
| `status` | string | Provider status for the book tables request. |
| `tabs` | array<object> | Tab metadata returned for the selected book. |
| `transactionId` | string | Provider transaction identifier for the request. |

## Native endpoint

Through the native Timetonic API, this operation is `POST` (base URL `https://timetonic.com/live/api.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-book-tables.md) for the provider-specific parameters and requirements.

