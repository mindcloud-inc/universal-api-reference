# Chargeblast: Fetch Descriptors

Retrieves descriptors from Chargeblast.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-descriptors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chargeblast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-descriptors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-descriptors/run', {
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
      "descriptors": [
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
| `descriptors` | array<object> | The descriptors associated with the current Chargeblast account. |

## Native endpoint

Through the native Chargeblast API, this operation is `GET /api/descriptors` (base URL `https://api.chargeblast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-descriptors.md) for the provider-specific parameters and requirements.

