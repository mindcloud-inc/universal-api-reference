# smapOne: List smaps

Retrieves smaps from smapOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-smaps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smapOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-smaps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-smaps/run', {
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
      "lastPublishedVersion": {},
      "name": "Ava Chen",
      "smapId": "string",
      "totalDataCount": 1,
      "totalOpenTasksCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lastPublishedVersion` | object |  |
| `name` | string |  |
| `smapId` | string |  |
| `totalDataCount` | number |  |
| `totalOpenTasksCount` | number |  |

## Native endpoint

Through the native smapOne API, this operation is `GET /v1/Smaps` (base URL `https://platform.smapone.com/Backend`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-smaps.md) for the provider-specific parameters and requirements.

