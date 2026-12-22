# Google Cloud Storage: Move Object

Moves an object within a bucket in Google Cloud Storage.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleCloudStorage/actions/move-object/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Cloud Storage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudStorage/actions/move-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucket": "string",
    "sourceObject": "string",
    "destinationObject": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCloudStorage/actions/move-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bucket": "string",
      "sourceObject": "string",
      "destinationObject": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bucket` | list<string> | yes | Bucket containing the object. |
| `sourceObject` | string | yes | Current object name. |
| `destinationObject` | string | yes | New object name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bucket": "string",
      "contentType": "string",
      "generation": "string",
      "id": "string",
      "name": "Ava Chen",
      "size": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucket` | string |  |
| `contentType` | string |  |
| `generation` | string |  |
| `id` | string |  |
| `name` | string |  |
| `size` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Google Cloud Storage API, this operation is `POST /storage/v1/b/:bucket/o/:sourceObject/moveTo/o/:destinationObject` (base URL `https://storage.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-object.md) for the provider-specific parameters and requirements.

