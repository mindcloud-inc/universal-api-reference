# Google Mail: Get Profile

Retrieves the current user's Gmail profile.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-profile/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `alt` | string | no | default: 'json'. Media, and proto also available. Default: `json`. |
| `xgafv` | string | no | E(x)tended (G)oogle (A)PI (F)ormat (V)ersion. This is an error format version parameter. The parameter determines the format of error messages returned by the API. Options are (1) legacy error format or (2) the standard error format with enhanced error detail. Default: `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emailAddress": "ava@example.com",
      "historyId": "string",
      "messagesTotal": 1,
      "threadsTotal": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailAddress` | string |  |
| `historyId` | string |  |
| `messagesTotal` | number |  |
| `threadsTotal` | number |  |

## Native endpoint

Through the native Google Mail API, this operation is `GET /profile` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile.md) for the provider-specific parameters and requirements.

