# Loop Returns: Get Happy Returns Shipments



```
POST https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/get-happy-returns-shipments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loop Returns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/get-happy-returns-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/get-happy-returns-shipments/run', {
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
| `from` | string | no | Example: `2026-10-09T00:00:00Z`. |
| `to` | string | no | Example: `2026-11-08T23:59:59Z`. |
| `page` | number | no | Default: `1`. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentPage": 1,
      "firstPageUrl": "https://example.com",
      "from": {},
      "lastPage": 1,
      "lastPageUrl": "https://example.com",
      "links": [
        {
          "active": true,
          "label": "https://example.com",
          "page": {},
          "url": {}
        }
      ],
      "nextPageUrl": {},
      "path": "string",
      "perPage": 1,
      "prevPageUrl": {},
      "to": {},
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPage` | number |  |
| `firstPageUrl` | string |  |
| `from` | object |  |
| `lastPage` | number |  |
| `lastPageUrl` | string |  |
| `links[].active` | boolean |  |
| `links[].label` | string |  |
| `links[].page` | object |  |
| `links[].url` | object |  |
| `nextPageUrl` | object |  |
| `path` | string |  |
| `perPage` | number |  |
| `prevPageUrl` | object |  |
| `to` | object |  |
| `total` | number |  |

## Native endpoint

Through the native Loop Returns API, this operation is `GET /happy-returns/shipments` (base URL `https://api.loopreturns.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-happy-returns-shipments.md) for the provider-specific parameters and requirements.

