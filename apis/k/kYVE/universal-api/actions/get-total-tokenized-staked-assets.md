# KYVE: Get Total Tokenized Staked Assets



```
POST https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-total-tokenized-staked-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KYVE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-total-tokenized-staked-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-total-tokenized-staked-assets/run', {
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
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | object |  |

## Native endpoint

Through the native KYVE API, this operation is `GET /kyve/liquid/v1beta1/total_tokenize_shared_assets` (base URL `https://api.kyve.network`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-total-tokenized-staked-assets.md) for the provider-specific parameters and requirements.

