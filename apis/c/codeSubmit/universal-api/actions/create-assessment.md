# CodeSubmit: Create Assessment



```
POST https://connect.mindcloud.co/v2/universal/apps/codeSubmit/actions/create-assessment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CodeSubmit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeSubmit/actions/create-assessment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeSubmit/actions/create-assessment/run', {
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
| `description` | string | no | Assessment description |
| `forkId` | string | no | Fork identifier |
| `name` | string | no | Assessment name |
| `role` | string | no | Assessment role or track |
| `slug` | string | no | Assessment slug |
| `templateId` | string | no | Template identifier |
| `templateMeta` | string | no | Template metadata |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CodeSubmit API returns.

## Native endpoint

Through the native CodeSubmit API, this operation is `POST /api/external/tests` (base URL `https://app.codesubmit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-assessment.md) for the provider-specific parameters and requirements.

