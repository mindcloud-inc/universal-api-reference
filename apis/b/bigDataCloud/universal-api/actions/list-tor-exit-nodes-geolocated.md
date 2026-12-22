# BigDataCloud: List Tor Exit Nodes Geolocated

Retrieves geolocated Tor exit nodes from BigDataCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/list-tor-exit-nodes-geolocated/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigDataCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/list-tor-exit-nodes-geolocated/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/list-tor-exit-nodes-geolocated/run', {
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
| `batchSize` | number | no | Requested batch size. Maximum value is 1000. Example: `10`. |
| `offset` | number | no | Number of entries to skip. Default: `0`. Example: `0`. |
| `sort` | string | no | Sort by ip, countryCode, countryName, or carriers. Default: `ip`. Example: `ip`. |
| `order` | string | no | Sort order: asc or desc. Default: `asc`. Example: `asc`. |
| `localityLanguage` | string | no | Preferred language for localized country names. Default: `en`. Example: `en`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batch": 1,
      "nodes": [
        {}
      ],
      "offset": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batch` | number | Number of entries in the current batch. |
| `nodes` | array<object> | Array of geolocated Tor exit node entries returned for the current batch. |
| `offset` | number | Number of entries skipped. |
| `total` | number | Total number of Tor exit nodes available. |

## Native endpoint

Through the native BigDataCloud API, this operation is `GET /data/tor-exit-nodes-list` (base URL `https://api-bdc.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tor-exit-nodes-geolocated.md) for the provider-specific parameters and requirements.

