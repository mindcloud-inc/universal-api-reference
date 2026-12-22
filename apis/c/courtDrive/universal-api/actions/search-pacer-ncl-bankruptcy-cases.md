# Court Drive: Search PACER NCL Bankruptcy Cases



```
POST https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/search-pacer-ncl-bankruptcy-cases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Court Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/search-pacer-ncl-bankruptcy-cases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/search-pacer-ncl-bankruptcy-cases/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "cases": [
        {}
      ],
      "config": {},
      "links": {},
      "parties": [
        {}
      ],
      "receipts": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cases` | array<object> |  |
| `config` | object |  |
| `links` | object |  |
| `parties` | array<object> |  |
| `receipts` | array<object> |  |

## Native endpoint

Through the native Court Drive API, this operation is `POST /pacer/ncl/bankruptcy` (base URL `https://v1.courtapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-pacer-ncl-bankruptcy-cases.md) for the provider-specific parameters and requirements.

