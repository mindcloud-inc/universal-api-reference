# UniOne: Get Event Dump Job

Retrieves an event dump job from UniOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-event-dump-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UniOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-event-dump-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dumpId": "Gqfasjh34tlasd"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-event-dump-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dumpId": "Gqfasjh34tlasd"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dumpId` | string | yes | Dump identifier returned by Create Event Dump Job. Example: `Gqfasjh34tlasd`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event_dump": {
        "dump_id": "string",
        "dump_status": "string",
        "files": [
          {}
        ]
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event_dump.dump_id` | string |  |
| `event_dump.dump_status` | string |  |
| `event_dump.files` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native UniOne API, this operation is `POST event-dump/get.json` (base URL `https://api.unione.io/en/transactional/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-dump-job.md) for the provider-specific parameters and requirements.

