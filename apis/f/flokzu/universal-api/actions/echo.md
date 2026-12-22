# Flokzu: Echo



```
POST https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/echo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flokzu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/echo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/echo/run', {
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
      "param_string": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `param_string` | string | Echoed string value returned by the JSON Echo endpoint when param_string is provided. |

## Native endpoint

Through the native Flokzu API, this operation is `POST /commons/JSON/echo` (base URL `https://app.flokzu.com/flokzuopenapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/echo.md) for the provider-specific parameters and requirements.

