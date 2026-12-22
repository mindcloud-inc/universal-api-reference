# Wistia: Restore Media

Restores archived media to your Wistia account.

```
POST https://connect.mindcloud.co/v2/universal/apps/wistia/actions/restore-media/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wistia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wistia/actions/restore-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaHashedIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wistia/actions/restore-media/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaHashedIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaHashedIds[]` | array<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backgroundJobStatus": {
        "id": 1,
        "status": "string"
      },
      "container": {
        "hashedId": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backgroundJobStatus` | object | A background job keeps track of the progress of an asynchronous task, e.g bulk archiving media, translating media, etc. |
| `backgroundJobStatus.id` | number | The ID of the background job that's been queued for the request. |
| `backgroundJobStatus.status` | string | The status of the background job that's been queued for the request. |
| `container` | object |  |
| `container.hashedId` | string | The hashed ID of the container the medias will be restored to. |
| `container.name` | string | The display name of the container the medias will be restored to. |
| `container.type` | string | The type of container the medias will be restored to. |
| `message` | string | A confirmation message that the background job has been queued. |

## Native endpoint

Through the native Wistia API, this operation is `PUT /modern/medias/restore` (base URL `https://api.wistia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/restore-media.md) for the provider-specific parameters and requirements.

