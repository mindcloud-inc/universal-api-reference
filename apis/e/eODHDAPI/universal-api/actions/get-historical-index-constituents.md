# EODHD: Get Historical Index Constituents

Retrieves historical index constituents from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-historical-index-constituents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-historical-index-constituents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indexSymbol": "GSPC.INDX"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-historical-index-constituents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indexSymbol": "GSPC.INDX"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indexSymbol` | string | yes | EODHD index symbol, such as `GSPC.INDX`. Example: `GSPC.INDX`. |
| `from` | date | no | Start date in `YYYY-MM-DD` format. Example: `2020-01-01`. |
| `to` | date | no | End date in `YYYY-MM-DD` format. Example: `2023-01-01`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "components": [
        {}
      ],
      "date": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `components` | array<object> | Index constituent components for the snapshot. |
| `date` | date | Constituent snapshot date. |

## Native endpoint

Through the native EODHD API, this operation is `GET /fundamentals/{indexSymbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-historical-index-constituents.md) for the provider-specific parameters and requirements.

