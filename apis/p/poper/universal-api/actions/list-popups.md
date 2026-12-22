# Poper: List Popups

Retrieves all popups from your Poper account.

```
POST https://connect.mindcloud.co/v2/universal/apps/poper/actions/list-popups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Poper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poper/actions/list-popups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poper/actions/list-popups/run', {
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
      "popups": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `popups` | array<object> | Array of popups returned for the authenticated Poper account. |

## Native endpoint

Through the native Poper API, this operation is `POST /popup/list` (base URL `https://api.poper.ai/general/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-popups.md) for the provider-specific parameters and requirements.

