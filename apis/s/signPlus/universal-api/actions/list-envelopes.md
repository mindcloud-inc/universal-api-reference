# Sign.Plus: List Envelopes



```
POST https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelopes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sign.Plus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelopes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelopes/run', {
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
      "envelopes": [
        {}
      ],
      "has_next_page": true,
      "has_previous_page": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `envelopes` | array<object> |  |
| `has_next_page` | boolean |  |
| `has_previous_page` | boolean |  |

## Native endpoint

Through the native Sign.Plus API, this operation is `POST /envelopes` (base URL `https://restapi.sign.plus/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-envelopes.md) for the provider-specific parameters and requirements.

