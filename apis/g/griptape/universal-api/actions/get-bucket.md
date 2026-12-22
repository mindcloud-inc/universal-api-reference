# Griptape: Get Bucket

Retrieves a bucket from Griptape.

```
POST https://connect.mindcloud.co/v2/universal/apps/griptape/actions/get-bucket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Griptape `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/griptape/actions/get-bucket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucketId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/griptape/actions/get-bucket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bucketId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bucketId` | string | yes | The bucket ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bucket_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "organization_default": true,
      "organization_id": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucket_id` | string |  |
| `created_at` | date |  |
| `name` | string |  |
| `organization_default` | boolean |  |
| `organization_id` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Griptape API, this operation is `GET /api/buckets/:bucket_id` (base URL `https://cloud.griptape.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bucket.md) for the provider-specific parameters and requirements.

