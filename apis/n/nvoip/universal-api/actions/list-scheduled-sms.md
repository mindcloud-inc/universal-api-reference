# Nvoip: List Scheduled SMS



```
POST https://connect.mindcloud.co/v2/universal/apps/nvoip/actions/list-scheduled-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nvoip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nvoip/actions/list-scheduled-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nvoip/actions/list-scheduled-sms/run', {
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
      "id": "string",
      "message": "string",
      "schedulingDate": "string",
      "toNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Scheduled SMS identifier. |
| `message` | string | Scheduled SMS content. |
| `schedulingDate` | string | Scheduled delivery datetime. |
| `toNumber` | string | Destination number. |

## Native endpoint

Through the native Nvoip API, this operation is `GET /list/sched/torpedo` (base URL `https://api.nvoip.com.br/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scheduled-sms.md) for the provider-specific parameters and requirements.

