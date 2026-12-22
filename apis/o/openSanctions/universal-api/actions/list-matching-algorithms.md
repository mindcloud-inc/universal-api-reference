# OpenSanctions: List Matching Algorithms



```
POST https://connect.mindcloud.co/v2/universal/apps/openSanctions/actions/list-matching-algorithms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenSanctions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSanctions/actions/list-matching-algorithms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSanctions/actions/list-matching-algorithms/run', {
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
      "algorithms": [
        {}
      ],
      "best": "string",
      "default": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `algorithms` | array<object> | Available matching algorithms. |
| `best` | string | Best/current algorithm name. |
| `default` | string | Default algorithm alias. |

## Native endpoint

Through the native OpenSanctions API, this operation is `GET /algorithms` (base URL `https://api.opensanctions.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-matching-algorithms.md) for the provider-specific parameters and requirements.

