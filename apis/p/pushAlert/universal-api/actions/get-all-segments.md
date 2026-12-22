# PushAlert: Get All Segments



```
POST https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-all-segments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PushAlert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-all-segments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-all-segments/run', {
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
      "segments": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `segments` | array<object> | List of PushAlert segments returned by the API. |
| `success` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native PushAlert API, this operation is `GET /rest/v2/web-push/segments` (base URL `https://api.pushalert.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-segments.md) for the provider-specific parameters and requirements.

