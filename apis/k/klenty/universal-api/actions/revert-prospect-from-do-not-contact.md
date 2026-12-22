# Klenty: Revert Prospect From Do Not Contact

Reverts a prospect from do not contact in Klenty.

```
POST https://connect.mindcloud.co/v2/universal/apps/klenty/actions/revert-prospect-from-do-not-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Klenty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klenty/actions/revert-prospect-from-do-not-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com",
    "emailPayload": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/klenty/actions/revert-prospect-from-do-not-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com",
      "emailPayload": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Prospect email to revert from Do Not Contact. |
| `emailPayload` | string | yes | Same prospect email, sent in the request body as required by Klenty. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | boolean |  |

## Native endpoint

Through the native Klenty API, this operation is `POST /prospects/:email/revertStatusToDoNotContact` (base URL `https://api.klenty.com/apis/v1/user/{{credentials.username}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/revert-prospect-from-do-not-contact.md) for the provider-specific parameters and requirements.

