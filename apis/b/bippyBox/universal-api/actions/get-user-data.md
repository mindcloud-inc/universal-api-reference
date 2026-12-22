# BippyBox: Get User Data

Retrieves BippyBox account data, devices, colors, and audio files.

```
POST https://connect.mindcloud.co/v2/universal/apps/bippyBox/actions/get-user-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BippyBox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bippyBox/actions/get-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bippyBox/actions/get-user-data/run', {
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
      "audioFiles": [
        {}
      ],
      "claimedDevices": [
        {}
      ],
      "colors": [
        {}
      ],
      "createdAt": {
        "_nanoseconds": 1,
        "_seconds": 1
      },
      "email": "ava@example.com",
      "firstname": "Ava",
      "isAdmin": true,
      "lastname": "Chen",
      "thingsboardCustomerId": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioFiles` | array<object> | Uploaded audio files available to the account. |
| `claimedDevices` | array<object> | Connected BippyBox devices claimed by the account. |
| `colors` | array<object> | Saved trigger colors for the account. |
| `createdAt` | object | Firestore-style account creation timestamp object. |
| `createdAt._nanoseconds` | number | Creation timestamp nanoseconds component. |
| `createdAt._seconds` | number | Creation timestamp seconds component. |
| `email` | string | The email address on the BippyBox account. |
| `firstname` | string | The account first name. |
| `isAdmin` | boolean | Whether the user has admin privileges. |
| `lastname` | string | The account last name. |
| `thingsboardCustomerId` | string | The linked ThingsBoard customer identifier. |
| `uid` | string | The BippyBox user UID. |

## Native endpoint

Through the native BippyBox API, this operation is `GET /getuserdata` (base URL `https://app.bippybox.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-data.md) for the provider-specific parameters and requirements.

