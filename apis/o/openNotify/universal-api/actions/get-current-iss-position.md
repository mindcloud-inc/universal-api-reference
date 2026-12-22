# Open Notify: Get Current ISS Position



```
POST https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-current-iss-position/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Notify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-current-iss-position/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-current-iss-position/run', {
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
      "iss_position": {},
      "message": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `iss_position` | object | ISS latitude and longitude, preserved as provider strings. |
| `message` | string | Provider operation status. |
| `timestamp` | number | Unix timestamp for the reported position. |

## Native endpoint

Through the native Open Notify API, this operation is `GET /iss-now.json` (base URL `http://api.open-notify.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-iss-position.md) for the provider-specific parameters and requirements.

