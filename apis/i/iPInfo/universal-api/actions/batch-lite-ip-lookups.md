# IPInfo: Batch Lite IP Lookups



```
POST https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/batch-lite-ip-lookups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IPInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/batch-lite-ip-lookups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requests": "8.8.8.8,1.1.1.1/country"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/batch-lite-ip-lookups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requests": "8.8.8.8,1.1.1.1/country"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requests` | string | yes | JSON array of IPs or URL patterns to enrich in the Lite batch endpoint. Example: `8.8.8.8,1.1.1.1/country`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native IPInfo API returns.

## Native endpoint

Through the native IPInfo API, this operation is `POST /batch/lite` (base URL `https://api.ipinfo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-lite-ip-lookups.md) for the provider-specific parameters and requirements.

