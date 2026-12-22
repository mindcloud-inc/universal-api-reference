# Rownd Data Privacy: Get Sample User Profile Data



```
POST https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/get-sample-user-profile-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rownd Data Privacy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/get-sample-user-profile-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/get-sample-user-profile-data/run', {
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
      "data": {},
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Sample user profile payload. |
| `state` | string | Sample user state. |

## Native endpoint

Through the native Rownd Data Privacy API, this operation is `GET /users/__sample__/data` (base URL `https://api.rownd.io/applications/{{credentials.appId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sample-user-profile-data.md) for the provider-specific parameters and requirements.

