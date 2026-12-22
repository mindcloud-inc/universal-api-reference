# Xola: Get Batch Availability

Retrieves batch availability from Xola.

```
POST https://connect.mindcloud.co/v2/universal/apps/xola/actions/get-batch-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xola `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xola/actions/get-batch-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xola/actions/get-batch-availability/run', {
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
      "availabilityByExperience": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availabilityByExperience` | object | Availability map keyed by experience identifier. |

## Native endpoint

Through the native Xola API, this operation is `GET /availability` (base URL `https://sandbox.xola.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-availability.md) for the provider-specific parameters and requirements.

