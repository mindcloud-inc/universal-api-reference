# Appzi: Generate Client Framework Install Instructions

Generates client framework install snippets for Appzi.

```
POST https://connect.mindcloud.co/v2/universal/apps/appzi/actions/generate-client-framework-install-instructions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appzi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appzi/actions/generate-client-framework-install-instructions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalToken": "string",
    "framework": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appzi/actions/generate-client-framework-install-instructions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalToken": "string",
      "framework": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `portalToken` | string | yes | Portal token inserted into the generated framework install snippet. |
| `framework` | string | yes | Client framework documented by Appzi: react, vue, or angular. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Appzi API returns.

## Native endpoint

Through the native Appzi API, this operation is `GET https://docs.appzi.io/installation/` (base URL `https://api.appzi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-client-framework-install-instructions.md) for the provider-specific parameters and requirements.

