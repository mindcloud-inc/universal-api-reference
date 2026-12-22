# UniOne: Create Event Dump Job

Creates an event dump job in UniOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/create-event-dump-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UniOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/create-event-dump-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startTime": "2026-04-01 00:00:00"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/create-event-dump-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startTime": "2026-04-01 00:00:00"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startTime` | string | yes | UTC start of the dump window in YYYY-MM-DD hh:mm:ss format. Example: `2026-04-01 00:00:00`. |
| `limit` | number | no | Maximum number of events returned to the dump job. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dump_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dump_id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native UniOne API, this operation is `POST event-dump/create.json` (base URL `https://api.unione.io/en/transactional/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-event-dump-job.md) for the provider-specific parameters and requirements.

