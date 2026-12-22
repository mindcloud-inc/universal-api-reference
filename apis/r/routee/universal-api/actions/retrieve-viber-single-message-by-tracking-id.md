# Routee: Retrieve Viber Single Message by Tracking Id

Retrieves Viber single message by tracking id from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-viber-single-message-by-tracking-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-viber-single-message-by-tracking-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-viber-single-message-by-tracking-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingId` | string | yes | The tracking Id of the Viber single message. |
| `page` | number | no | The page number to retrieve, default value is 0 (meaning the first page). |
| `size` | number | no | The number of items to retrieve, default value is 20. |
| `sort` | number | no | The field name that will be used to sort the results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicationName": "Ava Chen",
      "country": "string",
      "direction": "string",
      "expireOnDelivery": true,
      "from": "string",
      "message": "string",
      "originatingService": "string",
      "price": 1,
      "sessionMessage": true,
      "status": {
        "date": "string",
        "reason": {
          "description": "string",
          "detailedStatus": "string"
        },
        "status": "string"
      },
      "to": "string",
      "trackingId": "string",
      "ttl": "string",
      "viberVideo": {
        "duration": 1,
        "fileSize": 1,
        "videoThumbnail": "string",
        "videoUrl": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationName` | string |  |
| `country` | string |  |
| `direction` | string |  |
| `expireOnDelivery` | boolean |  |
| `from` | string |  |
| `message` | string |  |
| `originatingService` | string |  |
| `price` | number |  |
| `sessionMessage` | boolean |  |
| `status` | object |  |
| `status.date` | string |  |
| `status.reason` | object |  |
| `status.reason.description` | string |  |
| `status.reason.detailedStatus` | string |  |
| `status.status` | string |  |
| `to` | string |  |
| `trackingId` | string |  |
| `ttl` | string |  |
| `viberVideo` | object |  |
| `viberVideo.duration` | number |  |
| `viberVideo.fileSize` | number |  |
| `viberVideo.videoThumbnail` | string |  |
| `viberVideo.videoUrl` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /viber/tracking/:trackingId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-viber-single-message-by-tracking-id.md) for the provider-specific parameters and requirements.

