# Bitly: Get User

Retrieves the current authenticated Bitly user.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-user/run', {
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
      "created": "string",
      "defaultGroupGuid": "string",
      "emails": [
        {
          "email": "ava@example.com",
          "isPrimary": true,
          "isVerified": true
        }
      ],
      "is2faEnabled": true,
      "isActive": true,
      "isSsoUser": true,
      "login": "string",
      "modified": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `defaultGroupGuid` | string |  |
| `emails[].email` | string |  |
| `emails[].isPrimary` | boolean |  |
| `emails[].isVerified` | boolean |  |
| `is2faEnabled` | boolean |  |
| `isActive` | boolean |  |
| `isSsoUser` | boolean |  |
| `login` | string |  |
| `modified` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Bitly API, this operation is `GET /user` (base URL `https://api-ssl.bitly.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

