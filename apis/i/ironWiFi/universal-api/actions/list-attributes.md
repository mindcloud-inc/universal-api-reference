# IronWiFi: List Attributes

Retrieves attributes for a specific table from IronWiFi.

```
POST https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-attributes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IronWiFi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-attributes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-attributes/run', {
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
| `value` | string | Attribute payload returned by IronWiFi. This endpoint may return an empty string when no attributes match the requested table. |

## Native endpoint

Through the native IronWiFi API, this operation is `GET /attributes` (base URL `https://console.ironwifi.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-attributes.md) for the provider-specific parameters and requirements.

