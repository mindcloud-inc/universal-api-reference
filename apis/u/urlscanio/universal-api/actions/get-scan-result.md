# urlscan.io: Get Scan Result

Retrieves a scan result from urlscan.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-scan-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a urlscan.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-scan-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-scan-result/run', {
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
| `scanId` | string | no | The scan UUID returned by urlscan. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "lists": {},
      "meta": {},
      "page": {},
      "stats": {},
      "task": {},
      "verdicts": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `lists` | object |  |
| `meta` | object |  |
| `page` | object |  |
| `stats` | object |  |
| `task` | object |  |
| `verdicts` | object |  |

## Native endpoint

Through the native urlscan.io API, this operation is `GET /api/v1/result/{scanId}/` (base URL `https://urlscan.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scan-result.md) for the provider-specific parameters and requirements.

