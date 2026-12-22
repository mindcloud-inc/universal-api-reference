# LastPass: Require Master Password Change

Requires a LastPass user to change their master password.

```
POST https://connect.mindcloud.co/v2/universal/apps/lastPass/actions/require-master-password-change/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LastPass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lastPass/actions/require-master-password-change/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lastPass/actions/require-master-password-change/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The email address of the user who should be prompted to change their master password. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string |  |
| `status` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native LastPass API, this operation is `POST /enterpriseapi.php` (base URL `https://lastpass.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/require-master-password-change.md) for the provider-specific parameters and requirements.

