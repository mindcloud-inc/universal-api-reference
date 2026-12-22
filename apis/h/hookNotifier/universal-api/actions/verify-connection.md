# Hook.Notifier: Verify Connection

Sends a fixed test notification through Hook.Notifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/hookNotifier/actions/verify-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hook.Notifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hookNotifier/actions/verify-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hookNotifier/actions/verify-connection/run', {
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
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | Hook.Notifier success status. |

## Native endpoint

Through the native Hook.Notifier API, this operation is `POST /` (base URL `https://hooknotifier.com/{{credentials.identifier}}/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-connection.md) for the provider-specific parameters and requirements.

