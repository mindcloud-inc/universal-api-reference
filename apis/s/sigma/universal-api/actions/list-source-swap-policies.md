# Sigma: List Source Swap Policies



```
POST https://connect.mindcloud.co/v2/universal/apps/sigma/actions/list-source-swap-policies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sigma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigma/actions/list-source-swap-policies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigma/actions/list-source-swap-policies/run', {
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
      "entries": [
        {}
      ],
      "nextPage": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entries` | array<object> | Source swap policy entries |
| `nextPage` | string | Cursor for the next page of source swap policies |
| `total` | number | Total number of source swap policies |

## Native endpoint

Through the native Sigma API, this operation is `GET /v2/sourceSwapPolicies` (base URL `https://aws-api.sigmacomputing.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-source-swap-policies.md) for the provider-specific parameters and requirements.

