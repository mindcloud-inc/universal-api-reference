# PrintNode: Simulate Test Scale Measurement

Simulates a test scale measurement in PrintNode.

```
POST https://connect.mindcloud.co/v2/universal/apps/printNode/actions/simulate-test-scale-measurement/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PrintNode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printNode/actions/simulate-test-scale-measurement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printNode/actions/simulate-test-scale-measurement/run', {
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
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Empty response body because the PrintNode test-scale trigger endpoint returns HTTP 204 No Content. |

## Native endpoint

Through the native PrintNode API, this operation is `PUT /scale` (base URL `https://api.printnode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/simulate-test-scale-measurement.md) for the provider-specific parameters and requirements.

