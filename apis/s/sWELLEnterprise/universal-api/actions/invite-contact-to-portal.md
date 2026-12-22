# SWELLEnterprise: Invite Contact To Portal

Sends a portal invitation to a contact in SWELLEnterprise.

```
POST https://connect.mindcloud.co/v2/universal/apps/sWELLEnterprise/actions/invite-contact-to-portal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SWELLEnterprise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sWELLEnterprise/actions/invite-contact-to-portal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sWELLEnterprise/actions/invite-contact-to-portal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | number | yes | The ID of the contact to invite. |
| `customMessage` | string | no | Optional custom message to include in the invitation email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `token` | string |  |

## Native endpoint

Through the native SWELLEnterprise API, this operation is `POST /client-portal/contacts/:contactId/invite` (base URL `https://dashboard.swellsystem.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/invite-contact-to-portal.md) for the provider-specific parameters and requirements.

