# EzzyCRM: List Lost Reasons



```
POST https://connect.mindcloud.co/v2/universal/apps/ezzyCRM/actions/list-lost-reasons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EzzyCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ezzyCRM/actions/list-lost-reasons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ezzyCRM/actions/list-lost-reasons/run', {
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
      "lostReasonId": 1,
      "lostReasonName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lostReasonId` | number |  |
| `lostReasonName` | string |  |

## Native endpoint

Through the native EzzyCRM API, this operation is `GET /api/getalllostreasons` (base URL `https://ezzycrm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lost-reasons.md) for the provider-specific parameters and requirements.

