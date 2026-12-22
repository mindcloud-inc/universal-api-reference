# PixieBrix: Get Organization

Retrieves an organization from PixieBrix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixieBrix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationPk": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationPk": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationPk` | string | yes | PixieBrix organization identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ai_default_chat_copilot": true,
      "default_role": 1,
      "enable_invitations": true,
      "enforce_update_millis": 1,
      "id": "string",
      "members": [
        {}
      ],
      "name": "Ava Chen",
      "scope": "string",
      "session_idle_timeout_minutes": 1,
      "trial_end_timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ai_default_chat_copilot` | boolean |  |
| `default_role` | number |  |
| `enable_invitations` | boolean |  |
| `enforce_update_millis` | number |  |
| `id` | string |  |
| `members` | array<object> |  |
| `name` | string |  |
| `scope` | string |  |
| `session_idle_timeout_minutes` | number |  |
| `trial_end_timestamp` | date |  |

## Native endpoint

Through the native PixieBrix API, this operation is `GET /api/organizations/:organization_pk/` (base URL `https://app.pixiebrix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

