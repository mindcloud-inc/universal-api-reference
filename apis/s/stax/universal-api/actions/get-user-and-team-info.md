# Stax: Get User and Team Info

Retrieves your user and team details from Stax.

```
POST https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-user-and-team-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stax `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-user-and-team-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-user-and-team-info/run', {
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
      "merchant": {},
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `merchant` | object | Current merchant account details. |
| `user` | object | Current authenticated user details. |

## Native endpoint

Through the native Stax API, this operation is `GET /self` (base URL `https://apiprod.fattlabs.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-and-team-info.md) for the provider-specific parameters and requirements.

