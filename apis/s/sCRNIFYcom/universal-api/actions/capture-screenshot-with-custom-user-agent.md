# SCRNIFY.com: Capture Screenshot with Custom User Agent

Captures a screenshot in SCRNIFY.com with a custom user agent.

```
POST https://connect.mindcloud.co/v2/universal/apps/sCRNIFYcom/actions/capture-screenshot-with-custom-user-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SCRNIFY.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sCRNIFYcom/actions/capture-screenshot-with-custom-user-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sCRNIFYcom/actions/capture-screenshot-with-custom-user-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL of the page to capture. Example: `https://example.com`. |
| `userAgent` | string | no | Custom user agent string. Example: `Mozilla/5.0`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SCRNIFY.com API returns.

## Native endpoint

Through the native SCRNIFY.com API, this operation is `GET /capture` (base URL `https://api.scrnify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/capture-screenshot-with-custom-user-agent.md) for the provider-specific parameters and requirements.

