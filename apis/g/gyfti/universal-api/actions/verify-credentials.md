# gyfti: Verify Credentials

Verifies gyfti API credentials with an access token.

```
POST https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/verify-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a gyfti `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/verify-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/verify-credentials/run', {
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
      "state": "string",
      "user": {
        "_id": "string",
        "Company": "string",
        "Role": "string",
        "Status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `state` | string | Logged-in state returned by gyfti. |
| `user` | object | Logged-in gyfti user object. |
| `user._id` | string |  |
| `user.Company` | string |  |
| `user.Role` | string |  |
| `user.Status` | string |  |

## Native endpoint

Through the native gyfti API, this operation is `POST /wf/is_log` (base URL `https://app.gyfti.fr/api/1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-credentials.md) for the provider-specific parameters and requirements.

