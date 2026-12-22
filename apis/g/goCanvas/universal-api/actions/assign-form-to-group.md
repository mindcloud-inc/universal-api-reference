# GoCanvas: Assign Form to Group



```
POST https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/assign-form-to-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCanvas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/assign-form-to-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/assign-form-to-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes |  |
| `formId` | number | no | Provide this or Root Version ID. |
| `rootVersionId` | number | no | Provide this or Form ID. Selects the latest published form version. |
| `sendNotification` | boolean | no | Notify group members, subject to notification settings. Defaults to false. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GoCanvas API returns.

## Native endpoint

Through the native GoCanvas API, this operation is `POST /groups/:groupId/forms` (base URL `https://www.gocanvas.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/assign-form-to-group.md) for the provider-specific parameters and requirements.

