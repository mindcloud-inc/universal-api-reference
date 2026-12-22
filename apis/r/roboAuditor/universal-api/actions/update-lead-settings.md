# RoboAuditor: Update Lead Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/update-lead-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RoboAuditor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/update-lead-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/update-lead-settings/run', {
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
| `neverBounce` | number | no | Enable or disable real-time email validation (1 or 0). |
| `emailAddress` | number | no | Enable blocking specific email addresses (1 or 0). |
| `emailDomain` | number | no | Enable blocking specific email domains (1 or 0). |
| `whitelistRadio` | number | no | Enable URL blacklisting (1 or 0). |
| `addEmailAlert` | number | no | Enable email notifications for team members (1 or 0). |
| `whitelistUrls[]` | array<string> | no | Array of URLs to block. |
| `blockEmails[]` | array<string> | no | Array of blocked email addresses. |
| `blockDomains[]` | array<string> | no | Array of blocked email domains. |
| `alertEmails[]` | array<string> | no | Array of emails that receive notifications. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Provider returns an empty response body on successful update. |

## Native endpoint

Through the native RoboAuditor API, this operation is `POST /lead-settings` (base URL `https://app.siteauditor.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-lead-settings.md) for the provider-specific parameters and requirements.

