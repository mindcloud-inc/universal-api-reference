# GrassBlade LRS: Create State Document

Stores or updates a state document in GrassBlade LRS.

```
POST https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/create-state-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrassBlade LRS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/create-state-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": "https://mindcloud.dev/grassblade/activity/stage3-20260406",
    "agent": "[object Object]",
    "stateId": "mindcloud-state-stage3",
    "document": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/create-state-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityId": "https://mindcloud.dev/grassblade/activity/stage3-20260406",
      "agent": "[object Object]",
      "stateId": "mindcloud-state-stage3",
      "document": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityId` | string | yes | Example: `https://mindcloud.dev/grassblade/activity/stage3-20260406`. |
| `agent` | string | yes | Example: `[object Object]`. |
| `stateId` | string | yes | Example: `mindcloud-state-stage3`. |
| `document` | object | yes | Example: `[object Object]`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `registration` | string | no | Example: `7d1e5c30-1a57-4b72-bf87-23e7fd355f90`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GrassBlade LRS API returns.

## Native endpoint

Through the native GrassBlade LRS API, this operation is `POST /activities/state` (base URL `https://test.gblrs.com/xAPI`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-state-document.md) for the provider-specific parameters and requirements.

