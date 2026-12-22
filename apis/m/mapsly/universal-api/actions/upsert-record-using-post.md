# Mapsly: Upsert Record Using POST

Creates or updates a record in Mapsly using POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/mapsly/actions/upsert-record-using-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mapsly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mapsly/actions/upsert-record-using-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entity": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mapsly/actions/upsert-record-using-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entity": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entity` | string | yes | The Mapsly entity API name to target, such as Leads. |
| `id` | string | yes | The record identifier to insert or update. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callbackUrl` | string | no | Optional URL to receive async processing results. |
| `passthrough` | string | no | Optional value echoed back in callback payloads. |
| `async` | boolean | no | Queue the request instead of processing it synchronously. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Mapsly API returns.

## Native endpoint

Through the native Mapsly API, this operation is `POST /updaterecord` (base URL `https://api.mapsly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-record-using-post.md) for the provider-specific parameters and requirements.

