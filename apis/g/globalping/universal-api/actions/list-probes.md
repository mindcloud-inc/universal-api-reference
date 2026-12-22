# Globalping: List Probes

Retrieves available Globalping probes.

```
POST https://connect.mindcloud.co/v2/universal/apps/globalping/actions/list-probes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Globalping `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalping/actions/list-probes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalping/actions/list-probes/run', {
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
      "location": {},
      "resolvers": [
        "string"
      ],
      "tags": [
        "string"
      ],
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `location` | object | Probe geographic and network location details. |
| `resolvers` | array<string> | DNS resolvers configured on the probe. |
| `tags` | array<string> | Probe classification and user tags. |
| `version` | string | Probe software version. |

## Native endpoint

Through the native Globalping API, this operation is `GET /v1/probes` (base URL `https://api.globalping.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-probes.md) for the provider-specific parameters and requirements.

