# BrowserStack: List Sessions In Build

Retrieves build session records from BrowserStack Automate.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserStack/actions/list-sessions-in-build/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BrowserStack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserStack/actions/list-sessions-in-build/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "buildId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserStack/actions/list-sessions-in-build/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "buildId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `buildId` | string | yes | BrowserStack build hashed ID from List Builds. |
| `limit` | number | no | Maximum number of sessions to return. |
| `offset` | number | no | Offset for session list pagination. |
| `status` | string | no | Session status filter: running, done, timeout, or failed. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BrowserStack API returns.

## Native endpoint

Through the native BrowserStack API, this operation is `GET /automate/builds/:build_id/sessions.json` (base URL `https://api.browserstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sessions-in-build.md) for the provider-specific parameters and requirements.

