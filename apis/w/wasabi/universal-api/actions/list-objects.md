# Wasabi: List Objects

Retrieves objects from a specific bucket in Wasabi.

```
POST https://connect.mindcloud.co/v2/universal/apps/wasabi/actions/list-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wasabi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wasabi/actions/list-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucketName": "mindcloud-wasabi-agent-20260422-1214"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wasabi/actions/list-objects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bucketName": "mindcloud-wasabi-agent-20260422-1214"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bucketName` | string | yes | Name of the bucket to list objects from. Example: `mindcloud-wasabi-agent-20260422-1214`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bucketName": "Ava Chen",
      "eTag": "string",
      "key": "string",
      "lastModified": "2026-05-07T12:00:00.000Z",
      "size": 1,
      "storageClass": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucketName` | string | Bucket that contains the object. |
| `eTag` | string | Object entity tag. |
| `key` | string | Object key. |
| `lastModified` | date | Object last modified timestamp. |
| `size` | number | Object size in bytes. |
| `storageClass` | string | Object storage class. |

## Native endpoint

Through the native Wasabi API, this operation is `GET /:bucketName` (base URL `https://s3.wasabisys.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-objects.md) for the provider-specific parameters and requirements.

