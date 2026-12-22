# Switchur App: Get Switchboard Item Value



```
POST https://connect.mindcloud.co/v2/universal/apps/switchurApp/actions/get-switchboard-item-value/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Switchur App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/switchurApp/actions/get-switchboard-item-value/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/switchurApp/actions/get-switchboard-item-value/run', {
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
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Current Switchboard item value returned by Switchur. Empty string is possible when the item has no value. |

## Native endpoint

Through the native Switchur App API, this operation is `GET {{credentials.switchboardItemToken}}` (base URL `https://api.switchur.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-switchboard-item-value.md) for the provider-specific parameters and requirements.

