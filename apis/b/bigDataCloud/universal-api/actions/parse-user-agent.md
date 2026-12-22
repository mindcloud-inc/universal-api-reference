# BigDataCloud: Parse User Agent

Parses a user agent in BigDataCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/parse-user-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigDataCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/parse-user-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/parse-user-agent/run', {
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
| `userAgentRaw` | string | no | User agent string input. Example: `Mozilla/5.0 (iPhone; CPU iPhone OS 7_0 like Mac OS X)`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "device": "string",
      "family": "string",
      "isMobile": true,
      "isSpider": true,
      "os": "string",
      "userAgent": "string",
      "userAgentDisplay": "string",
      "versionMajor": "string",
      "versionMinor": "string",
      "versionPatch": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `device` | string |  |
| `family` | string |  |
| `isMobile` | boolean |  |
| `isSpider` | boolean |  |
| `os` | string |  |
| `userAgent` | string |  |
| `userAgentDisplay` | string |  |
| `versionMajor` | string |  |
| `versionMinor` | string |  |
| `versionPatch` | string |  |

## Native endpoint

Through the native BigDataCloud API, this operation is `GET /data/user-agent-info` (base URL `https://api-bdc.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-user-agent.md) for the provider-specific parameters and requirements.

