# pixx.io: Get Upload Link

Retrieves an upload link from your pixx.io workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/get-upload-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pixx.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/get-upload-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uploadLinkId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/get-upload-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uploadLinkId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uploadLinkId` | number | yes | The upload link ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true,
      "uploadLink": {
        "id": 1,
        "name": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |
| `uploadLink` | object |  |
| `uploadLink.id` | number |  |
| `uploadLink.name` | string |  |

## Native endpoint

Through the native pixx.io API, this operation is `GET /uploadLinks/:uploadlink_id` (base URL `https://mindcloudpixx260413.px.media/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-upload-link.md) for the provider-specific parameters and requirements.

