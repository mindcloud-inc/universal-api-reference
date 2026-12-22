# AWeber: Update Broadcast

Updates an existing broadcast in AWeber.

```
POST https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/update-broadcast/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AWeber `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/update-broadcast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "broadcastId": "string",
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/update-broadcast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "broadcastId": "string",
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes |  |
| `bodyAmp` | string | no |  |
| `bodyHtml` | string | no |  |
| `bodyText` | string | no |  |
| `broadcastId` | string | yes |  |
| `clickTrackingEnabled` | boolean | no |  |
| `excludeLists` | string | no |  |
| `facebookIntegration` | string | no |  |
| `includeLists` | string | no |  |
| `isArchived` | boolean | no |  |
| `listId` | string | yes |  |
| `notifyOnSend` | boolean | no |  |
| `segmentLink` | string | no |  |
| `subject` | string | no |  |
| `twitterIntegration` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AWeber API returns.

## Native endpoint

Through the native AWeber API, this operation is `PUT /accounts/:accountId/lists/:listId/broadcasts/:broadcastId` (base URL `https://api.aweber.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-broadcast.md) for the provider-specific parameters and requirements.

