# UserVitals: Unlink Feedback

Unlinks feedback from a parent idea or story.

```
POST https://connect.mindcloud.co/v2/universal/apps/userVitals/actions/unlink-feedback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UserVitals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userVitals/actions/unlink-feedback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parentId": "string",
    "publicItemTokenId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userVitals/actions/unlink-feedback/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parentId": "string",
      "publicItemTokenId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parentId` | string | yes | The parent idea or story id. |
| `publicItemTokenId` | string | yes | The Base64-encoded public item token id. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native UserVitals API returns.

## Native endpoint

Through the native UserVitals API, this operation is `DELETE /feedback/:publicItemTokenId/unlink/:parentId` (base URL `https://app.roadmap.space/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unlink-feedback.md) for the provider-specific parameters and requirements.

