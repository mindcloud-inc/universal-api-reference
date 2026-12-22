# IdentityCheck: Get Public Onboarding Form



```
POST https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/get-public-onboarding-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IdentityCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/get-public-onboarding-form/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/get-public-onboarding-form/run', {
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
| `id` | string | yes | Public onboarding identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abort": {
        "name": "Ava Chen",
        "redirect_url": "https://example.com",
        "type": "string"
      },
      "tfns": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abort.name` | string |  |
| `abort.redirect_url` | string |  |
| `abort.type` | string |  |
| `tfns` | string |  |

## Native endpoint

Through the native IdentityCheck API, this operation is `GET /public/onboarding/{id}` (base URL `https://identity.stackgo.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-public-onboarding-form.md) for the provider-specific parameters and requirements.

