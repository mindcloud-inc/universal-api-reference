# PyPI: Get PyPI Stats

Retrieves package size statistics from PyPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-py-pi-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PyPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-py-pi-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-py-pi-stats/run', {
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
      "top_packages": {},
      "total_packages_size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `top_packages` | object | Top packages by size in bytes. |
| `total_packages_size` | number | Total size of packages served by PyPI. |

## Native endpoint

Through the native PyPI API, this operation is `GET /stats/` (base URL `https://pypi.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-py-pi-stats.md) for the provider-specific parameters and requirements.

