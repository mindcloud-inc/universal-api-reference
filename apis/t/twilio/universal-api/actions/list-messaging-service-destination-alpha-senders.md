# Twilio: List Messaging Service Destination Alpha Senders

Retrieves messaging service destination alpha senders from Twilio.

```
POST https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-messaging-service-destination-alpha-senders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twilio `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-messaging-service-destination-alpha-senders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serviceSid": "{{credentials.twilioMessagingServiceSid}}"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-messaging-service-destination-alpha-senders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serviceSid": "{{credentials.twilioMessagingServiceSid}}"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `serviceSid` | string | yes | Default: `{{credentials.twilioMessagingServiceSid}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {
        "firstPageUrl": "https://example.com",
        "key": "string",
        "nextPageUrl": "https://example.com",
        "page": 1,
        "pageSize": 1,
        "previousPageUrl": "https://example.com",
        "url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta.firstPageUrl` | string |  |
| `meta.key` | string |  |
| `meta.nextPageUrl` | string |  |
| `meta.page` | number |  |
| `meta.pageSize` | number |  |
| `meta.previousPageUrl` | string |  |
| `meta.url` | string |  |

## Native endpoint

Through the native Twilio API, this operation is `GET https://messaging.twilio.com/v1/Services/:ServiceSid/DestinationAlphaSenders` (base URL `https://api.twilio.com/2010-04-01`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-messaging-service-destination-alpha-senders.md) for the provider-specific parameters and requirements.

