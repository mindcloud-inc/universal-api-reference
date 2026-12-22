# Dropcontact: Get Credits Left

Retrieves remaining credits from Dropcontact.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropcontact/actions/get-credits-left/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropcontact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropcontact/actions/get-credits-left/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropcontact/actions/get-credits-left/run', {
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
      "credits_left": 1,
      "error": true,
      "request_id": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits_left` | number |  |
| `error` | boolean |  |
| `request_id` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Dropcontact API, this operation is `POST /v1/enrich/all` (base URL `https://api.dropcontact.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credits-left.md) for the provider-specific parameters and requirements.

