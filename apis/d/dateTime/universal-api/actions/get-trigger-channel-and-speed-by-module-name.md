# Date & Time: Get Trigger Channel And Speed By Module Name



```
POST https://connect.mindcloud.co/v2/universal/apps/dateTime/actions/get-trigger-channel-and-speed-by-module-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Date & Time `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateTime/actions/get-trigger-channel-and-speed-by-module-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateTime/actions/get-trigger-channel-and-speed-by-module-name/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moduleName` | string | no | Full IFTTT trigger module name such as date_and_time.every_day_at. Default: `date_and_time.every_day_at`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "trigger": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `trigger` | object | Get Trigger Channel And Speed By Module Name response root. |

## Native endpoint

Through the native Date & Time API, this operation is `POST api/v3/graph` (base URL `https://ifttt.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-trigger-channel-and-speed-by-module-name.md) for the provider-specific parameters and requirements.

