# LightwaveRF Lighting: Add LinkPlus

Adds a Link Plus to LightwaveRF Lighting.

```
POST https://connect.mindcloud.co/v2/universal/apps/lightwaveRFLighting/actions/add-link-plus/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LightwaveRF Lighting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightwaveRFLighting/actions/add-link-plus/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "destinationId": "string",
    "authType": "string",
    "rootGroupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightwaveRFLighting/actions/add-link-plus/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "destinationId": "string",
      "authType": "string",
      "rootGroupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `destinationId` | string | yes | The destination identifier used when adding a LinkPlus hub. |
| `authType` | string | yes | The authentication type for the LinkPlus pairing request. |
| `rootGroupId` | string | yes | The root structure group identifier that should own the LinkPlus hub. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LightwaveRF Lighting API returns.

## Native endpoint

Through the native LightwaveRF Lighting API, this operation is `POST /v1/linkplus/add` (base URL `https://publicapi.lightwaverf.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-link-plus.md) for the provider-specific parameters and requirements.

