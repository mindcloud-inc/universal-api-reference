# ME-QR: List QRs

Retrieves all QR codes from ME-QR.

```
POST https://connect.mindcloud.co/v2/universal/apps/mEQR/actions/list-q-rs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ME-QR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mEQR/actions/list-q-rs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mEQR/actions/list-q-rs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Set page number. |
| `limit` | number | no | Set limit of qrs per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentPageNumber": 1,
      "items": [
        {}
      ],
      "lastPageNumber": 1,
      "numItemsPerPage": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPageNumber` | number |  |
| `items` | array<object> |  |
| `lastPageNumber` | number |  |
| `numItemsPerPage` | number |  |
| `total` | number |  |

## Native endpoint

Through the native ME-QR API, this operation is `GET /api/qr/list/` (base URL `https://me-qr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-q-rs.md) for the provider-specific parameters and requirements.

