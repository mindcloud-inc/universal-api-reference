# leadtributor.cloud: Test API Access

Retrieves an API access test result from leadtributor.cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/test-api-access/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a leadtributor.cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/test-api-access/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/test-api-access/run', {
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
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string | API access test response text. |

## Native endpoint

Through the native leadtributor.cloud API, this operation is `GET /test` (base URL `https://api.leadtributor.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-api-access.md) for the provider-specific parameters and requirements.

