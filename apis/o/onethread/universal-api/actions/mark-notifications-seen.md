# Onethread: Mark Notifications Seen



```
POST https://connect.mindcloud.co/v2/universal/apps/onethread/actions/mark-notifications-seen/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Onethread `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onethread/actions/mark-notifications-seen/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onethread/actions/mark-notifications-seen/run', {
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
      "$clusterTime": {},
      "electionId": "string",
      "n": 1,
      "nModified": 1,
      "ok": 1,
      "operationTime": "2026-05-07T12:00:00.000Z",
      "opTime": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$clusterTime` | object |  |
| `electionId` | string |  |
| `n` | number |  |
| `nModified` | number |  |
| `ok` | number |  |
| `operationTime` | date |  |
| `opTime` | object |  |

## Native endpoint

Through the native Onethread API, this operation is `GET /notifications/seen` (base URL `https://api.onethread.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mark-notifications-seen.md) for the provider-specific parameters and requirements.

