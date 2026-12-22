# Synchroteam: Get Job Photos

Retrieves photos for a job from Synchroteam.

```
POST https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/get-job-photos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Synchroteam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/get-job-photos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifierType": "string",
    "identifierValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/synchroteam/actions/get-job-photos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifierType": "string",
      "identifierValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifierType` | string | yes | Which identifier to use (for example: num, id, myId). |
| `identifierValue` | string | yes | The identifier value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "fileName": "Ava Chen",
      "imageData": "string",
      "job": {
        "id": "string",
        "myId": "string",
        "num": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string |  |
| `fileName` | string |  |
| `imageData` | string |  |
| `job.id` | string |  |
| `job.myId` | string |  |
| `job.num` | string |  |

## Native endpoint

Through the native Synchroteam API, this operation is `GET /Api/v2/Jobs/Photos` (base URL `https://ws.synchroteam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-photos.md) for the provider-specific parameters and requirements.

