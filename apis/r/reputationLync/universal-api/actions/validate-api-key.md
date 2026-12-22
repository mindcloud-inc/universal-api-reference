# ReputationLync: Validate API Key

Validates an API key in ReputationLync.

```
POST https://connect.mindcloud.co/v2/universal/apps/reputationLync/actions/validate-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ReputationLync `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reputationLync/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reputationLync/actions/validate-api-key/run', {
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
      "logId": 1,
      "result": "string",
      "status": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `logId` | number |  |
| `result` | string |  |
| `status` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native ReputationLync API, this operation is `POST /validateApiKey` (base URL `https://reputationlync.com/app/api/customer`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-api-key.md) for the provider-specific parameters and requirements.

