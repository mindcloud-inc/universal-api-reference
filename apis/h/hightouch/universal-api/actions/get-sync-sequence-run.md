# Hightouch: Get Sync Sequence Run

Retrieves a sync sequence run from Hightouch.

```
POST https://connect.mindcloud.co/v2/universal/apps/hightouch/actions/get-sync-sequence-run/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hightouch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hightouch/actions/get-sync-sequence-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "syncSequenceRunId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hightouch/actions/get-sync-sequence-run/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "syncSequenceRunId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `syncSequenceRunId` | string | yes | The sync sequence run ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "status": "string",
      "syncRuns": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Sync sequence run ID. |
| `status` | string | Sync sequence run status. |
| `syncRuns` | array<object> | Individual sync run statuses. |

## Native endpoint

Through the native Hightouch API, this operation is `GET /sync-sequences/runs/{syncSequenceRunId}` (base URL `https://api.hightouch.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sync-sequence-run.md) for the provider-specific parameters and requirements.

