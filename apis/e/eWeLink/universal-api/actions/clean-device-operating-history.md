# eWeLink: Clean Device Operating History

Deletes device operating history from eWeLink.

```
POST https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/clean-device-operating-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eWeLink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/clean-device-operating-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/clean-device-operating-history/run', {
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
      "error": 1,
      "msg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | number |  |
| `msg` | string |  |

## Native endpoint

Through the native eWeLink API, this operation is `DELETE /v2/device/history` (base URL `https://{{credentials.authorizeRequest.region}}-apia.coolkit.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/clean-device-operating-history.md) for the provider-specific parameters and requirements.

