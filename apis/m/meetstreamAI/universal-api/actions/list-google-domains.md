# Meetstream AI: List Google Domains

Retrieves Google domains from Meetstream AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-google-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Meetstream AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-google-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-google-domains/run', {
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
      "active_login_count": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "login_count": 1,
      "login_mode": "string",
      "max_concurrent_per_login": "string",
      "name": "Ava Chen",
      "sso_workspace_domain": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_login_count` | number |  |
| `created_at` | date |  |
| `login_count` | number |  |
| `login_mode` | string |  |
| `max_concurrent_per_login` | string |  |
| `name` | string |  |
| `sso_workspace_domain` | string |  |

## Native endpoint

Through the native Meetstream AI API, this operation is `GET /google-login-domains` (base URL `https://api.meetstream.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-google-domains.md) for the provider-specific parameters and requirements.

