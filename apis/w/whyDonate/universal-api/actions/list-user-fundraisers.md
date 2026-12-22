# WhyDonate: List User Fundraisers



```
POST https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-user-fundraisers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhyDonate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-user-fundraisers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-user-fundraisers/run', {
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
      "data": {
        "count": "string",
        "results": [
          {}
        ]
      },
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.count` | string |  |
| `data.results` | array<object> |  |
| `status` | number |  |

## Native endpoint

Through the native WhyDonate API, this operation is `GET /fundraiser/wordpress/all` (base URL `https://fundraiser.whydonate.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-fundraisers.md) for the provider-specific parameters and requirements.

