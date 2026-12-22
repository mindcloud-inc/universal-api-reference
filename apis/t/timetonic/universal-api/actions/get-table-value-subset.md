# Timetonic: Get Table Value Subset

Retrieves a subset of table values from Timetonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-table-value-subset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-table-value-subset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookOwner": "mindcloud",
    "categoryId": "651531",
    "fieldIds": "8729679,8729681",
    "rowIds": "147159906,147159938"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-table-value-subset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookOwner": "mindcloud",
      "categoryId": "651531",
      "fieldIds": "8729679,8729681",
      "rowIds": "147159906,147159938"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookOwner` | string | yes | Owner of the target book. Default: `mindcloud`. |
| `categoryId` | string | yes | Table/category id to read from. Default: `651531`. |
| `fieldIds` | string | yes | Comma-separated field ids to return. Default: `8729679,8729681`. |
| `rowIds` | string | yes | Comma-separated row ids to return. Default: `147159906,147159938`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "catId": 1,
      "createdVNB": "string",
      "req": "string",
      "sstamp": 1,
      "status": "string",
      "tableValues": [
        [
          "string"
        ]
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
| `catId` | number | Echoed table/category id. |
| `createdVNB` | string | TimeTonic backend version string. |
| `req` | string | Echoed provider request name. |
| `sstamp` | number | Provider sync stamp for the response. |
| `status` | string | Provider status for the subset request. |
| `tableValues` | array<array> | Subset values returned for the requested rows and fields. |
| `transactionId` | string | Provider transaction identifier for the request. |

## Native endpoint

Through the native Timetonic API, this operation is `POST` (base URL `https://timetonic.com/live/api.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-table-value-subset.md) for the provider-specific parameters and requirements.

