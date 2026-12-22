# IdentityCheck: Get Pre-Verification Setting



```
POST https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/get-pre-verification-setting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IdentityCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/get-pre-verification-setting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/get-pre-verification-setting/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | IdentityCheck pre-verification setting identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "action": "string",
        "email": "ava@example.com",
        "namePattern": "Ava Chen",
        "notificationEmail": "ava@example.com",
        "redirectToVerification": true,
        "taxAgent": "string",
        "verifyIndividualIdentity": true
      },
      "enabled": true,
      "id": "string",
      "misc": {
        "form_id": "string"
      },
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.action` | string |  |
| `data.email` | string |  |
| `data.namePattern` | string |  |
| `data.notificationEmail` | string |  |
| `data.redirectToVerification` | boolean |  |
| `data.taxAgent` | string |  |
| `data.verifyIndividualIdentity` | boolean |  |
| `enabled` | boolean |  |
| `id` | string |  |
| `misc.form_id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native IdentityCheck API, this operation is `GET /pre-verification-settings/{id}` (base URL `https://identity.stackgo.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pre-verification-setting.md) for the provider-specific parameters and requirements.

