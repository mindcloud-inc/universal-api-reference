# Moblico: Create User ID



```
POST https://connect.mindcloud.co/v2/universal/apps/moblico/actions/create-user-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moblico `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moblico/actions/create-user-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moblico/actions/create-user-id/run', {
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
      "UUID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `UUID` | string | Generated unique Moblico user ID. |

## Native endpoint

Through the native Moblico API, this operation is `GET /users/createId` (base URL `https://moblico.net/services/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-user-id.md) for the provider-specific parameters and requirements.

