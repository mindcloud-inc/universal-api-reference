# Appzi: Prepare CSP-Compatible Appzi Install

Retrieves a CSP-safe installation plan from Appzi.

```
POST https://connect.mindcloud.co/v2/universal/apps/appzi/actions/prepare-csp-compatible-appzi-install/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appzi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appzi/actions/prepare-csp-compatible-appzi-install/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalToken": "fYbQ6"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appzi/actions/prepare-csp-compatible-appzi-install/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalToken": "fYbQ6"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `portalToken` | string | yes | Portal token path segment used only to validate runtime against the existing Appzi probe surface. Example: `fYbQ6`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Appzi API returns.

## Native endpoint

Through the native Appzi API, this operation is `GET /api/probe/:portalToken` (base URL `https://api.appzi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/prepare-csp-compatible-appzi-install.md) for the provider-specific parameters and requirements.

