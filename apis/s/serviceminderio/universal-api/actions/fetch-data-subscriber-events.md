# serviceminder.io: Fetch Data Subscriber Events

Retrieves data subscriber events from ServiceMinder.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/fetch-data-subscriber-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/fetch-data-subscriber-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/fetch-data-subscriber-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventCount` | number | no | Maximum number of data subscriber events to fetch. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clearThroughId` | number | no | Clear events through this identifier after fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clearThroughId": 1,
      "eventCount": 1,
      "events": [
        {}
      ],
      "message": "string",
      "resultCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clearThroughId` | number |  |
| `eventCount` | number |  |
| `events` | array<object> |  |
| `message` | string |  |
| `resultCode` | number |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /datasubscriber/fetch` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-data-subscriber-events.md) for the provider-specific parameters and requirements.

