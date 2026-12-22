# MindCloud: Get Universal Action



```
POST https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/get-universal-action/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MindCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/get-universal-action/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "actionSlug": "string",
    "appSlug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/get-universal-action/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "actionSlug": "string",
      "appSlug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `actionSlug` | string | yes | Action Slug for this MindCloud v2 request. |
| `appSlug` | string | yes | App Slug for this MindCloud v2 request. |
| `fields` | string | no | Optional Fields query parameter documented by the MindCloud v2 API. |
| `version` | string | no | Optional Version query parameter documented by the MindCloud v2 API. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MindCloud API returns.

## Native endpoint

Through the native MindCloud API, this operation is `GET /v2/universal/apps/:appSlug/actions/:actionSlug` (base URL `https://connect.mindcloud.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-universal-action.md) for the provider-specific parameters and requirements.

