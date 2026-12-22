# Uniqode: Get Media Object

Retrieves a media object from your Uniqode account.

```
POST https://connect.mindcloud.co/v2/universal/apps/uniqode/actions/get-media-object/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uniqode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniqode/actions/get-media-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniqode/actions/get-media-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaId` | number | yes | The Uniqode media object ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content_type": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "folder": 1,
      "id": 1,
      "maintainer": 1,
      "modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "organization": 1,
      "s3_object_key": "string",
      "status": "string",
      "typeform_compatible": true,
      "typeform_url": "https://example.com",
      "url": "https://example.com",
      "visible": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content_type` | string |  |
| `created` | date |  |
| `folder` | number |  |
| `id` | number |  |
| `maintainer` | number |  |
| `modified` | date |  |
| `name` | string |  |
| `organization` | number |  |
| `s3_object_key` | string |  |
| `status` | string |  |
| `typeform_compatible` | boolean |  |
| `typeform_url` | string |  |
| `url` | string |  |
| `visible` | boolean |  |

## Native endpoint

Through the native Uniqode API, this operation is `GET /media/:mediaId/` (base URL `https://api.uniqode.com/api/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-media-object.md) for the provider-specific parameters and requirements.

