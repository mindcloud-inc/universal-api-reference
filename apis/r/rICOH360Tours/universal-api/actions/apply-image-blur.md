# RICOH360 Tours: Apply Image Blur



```
POST https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/apply-image-blur/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RICOH360 Tours `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/apply-image-blur/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/apply-image-blur/run', {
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
| `bucket` | string | no | Mask asset bucket. |
| `key` | string | no | Mask asset object key. |
| `mimeType` | string | no | Mask asset MIME type. |
| `radius` | string | no | Blur radius. |
| `region` | string | no | Mask asset region. |
| `roomId` | string | no | Room ID to blur. |
| `teamId` | string | no | Team ID that owns the room. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native RICOH360 Tours API returns.

## Native endpoint

Through the native RICOH360 Tours API, this operation is `POST /graphql` (base URL `https://bbomwcm27nhalfwjvwzy6qbrim.appsync-api.us-west-2.amazonaws.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/apply-image-blur.md) for the provider-specific parameters and requirements.

