# Maildroppa: List Field Matchers



```
POST https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/list-field-matchers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildroppa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/list-field-matchers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/list-field-matchers/run', {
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
      "label": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `label` | string | Matcher label. |
| `value` | string | Matcher value. |

## Native endpoint

Through the native Maildroppa API, this operation is `GET /field-type/matchers` (base URL `https://api.maildroppa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-field-matchers.md) for the provider-specific parameters and requirements.

