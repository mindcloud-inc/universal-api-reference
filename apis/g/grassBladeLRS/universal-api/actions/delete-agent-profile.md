# GrassBlade LRS: Delete Agent Profile

Deletes an agent profile from GrassBlade LRS.

```
POST https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/delete-agent-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrassBlade LRS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/delete-agent-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agent": "[object Object]",
    "profileId": "mindcloud-agent-profile-stage3"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/delete-agent-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agent": "[object Object]",
      "profileId": "mindcloud-agent-profile-stage3"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agent` | string | yes | Example: `[object Object]`. |
| `profileId` | string | yes | Example: `mindcloud-agent-profile-stage3`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GrassBlade LRS API returns.

## Native endpoint

Through the native GrassBlade LRS API, this operation is `DELETE /agents/profile` (base URL `https://test.gblrs.com/xAPI`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-agent-profile.md) for the provider-specific parameters and requirements.

