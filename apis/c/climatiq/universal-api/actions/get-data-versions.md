# Climatiq: Get Data Versions

Retrieves available data versions from Climatiq.

```
POST https://connect.mindcloud.co/v2/universal/apps/climatiq/actions/get-data-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Climatiq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/climatiq/actions/get-data-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/climatiq/actions/get-data-versions/run', {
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
      "latest": "string",
      "latest_major": 1,
      "latest_minor": 1,
      "latest_release": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `latest` | string | Deprecated latest major/minor data version label. |
| `latest_major` | number | Deprecated latest major data version. |
| `latest_minor` | number | Deprecated latest minor data version. |
| `latest_release` | string | Latest Climatiq data release. |

## Native endpoint

Through the native Climatiq API, this operation is `GET /data/v1/data-versions` (base URL `https://api.climatiq.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-versions.md) for the provider-specific parameters and requirements.

