# Jira Software Cloud: Get User

Retrieves a user from Jira Software Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jira Software Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "cloudId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "cloudId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Atlassian account ID to fetch. |
| `cloudId` | string | yes | Jira cloud site ID returned by Accessible Resources. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "accountType": "string",
      "active": true,
      "avatarUrls": {
        "48x48": "https://example.com"
      },
      "displayName": "Ava Chen",
      "emailAddress": "ava@example.com",
      "locale": "string",
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `accountType` | string |  |
| `active` | boolean |  |
| `avatarUrls.48x48` | string |  |
| `displayName` | string |  |
| `emailAddress` | string |  |
| `locale` | string |  |
| `timeZone` | string |  |

## Native endpoint

Through the native Jira Software Cloud API, this operation is `GET /ex/jira/:cloudId/rest/api/3/user` (base URL `https://api.atlassian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

