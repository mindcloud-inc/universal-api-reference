# SingleStore: Get Schedule Settings

Retrieves schedule settings from SingleStore.

```
POST https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/get-schedule-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SingleStore `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/get-schedule-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/get-schedule-settings/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "duration": 1,
      "isScheduled": true,
      "offset": 1,
      "type": "string",
      "weekFlags": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | number | Saved ingest schedule duration. |
| `isScheduled` | boolean | Whether scheduling is currently enabled. |
| `offset` | number | Saved ingest schedule offset. |
| `type` | string | Saved schedule type. |
| `weekFlags` | string | Weekday selection flags returned by the API. |

## Native endpoint

Through the native SingleStore API, this operation is `GET /config-sched` (base URL `https://{{credentials.flowEndpoint}}:30081/ingest/api/ingest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schedule-settings.md) for the provider-specific parameters and requirements.

