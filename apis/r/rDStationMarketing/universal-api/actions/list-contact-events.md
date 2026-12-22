# RD Station Marketing: List Contact Events



```
POST https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-contact-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RD Station Marketing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-contact-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-contact-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | Contact UUID in path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "eventFamily": "string",
      "eventIdentifier": "string",
      "eventTimestamp": "2026-05-07T12:00:00.000Z",
      "eventType": "string",
      "payload": {
        "email": "ava@example.com",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `eventFamily` | string |  |
| `eventIdentifier` | string |  |
| `eventTimestamp` | date |  |
| `eventType` | string |  |
| `payload.email` | string |  |
| `payload.name` | string |  |

## Native endpoint

Through the native RD Station Marketing API, this operation is `GET /platform/contacts/:uuid/events` (base URL `https://api.rd.services`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-events.md) for the provider-specific parameters and requirements.

