# Pipio: List Ethnicities

Finds supported avatar ethnicities in Pipio.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipio/actions/list-ethnicities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipio/actions/list-ethnicities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipio/actions/list-ethnicities/run', {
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
| `value` | string | Ethnicity value. |

## Native endpoint

Through the native Pipio API, this operation is `GET /actor/ethnicities/all` (base URL `https://avatar.pipio.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ethnicities.md) for the provider-specific parameters and requirements.

