# Histre: Retrieve User Settings

Retrieves user settings from Histre.

```
POST https://connect.mindcloud.co/v2/universal/apps/histre/actions/retrieve-user-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Histre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/histre/actions/retrieve-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/histre/actions/retrieve-user-settings/run', {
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
      "email": "ava@example.com",
      "external_id": "string",
      "history": true,
      "org_name": "Ava Chen",
      "pagesize": 1,
      "plan": "string",
      "tz": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Email address on the current Histre account. |
| `external_id` | string | External identifier for the current user. |
| `history` | boolean | Whether history tracking is enabled. |
| `org_name` | string | Organization name when present. |
| `pagesize` | number | Preferred page size setting. |
| `plan` | string | Current subscription plan. |
| `tz` | string | Configured timezone for the current user. |
| `username` | string | Current Histre username. |

## Native endpoint

Through the native Histre API, this operation is `GET /api/v1/settings/` (base URL `https://histre.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-user-settings.md) for the provider-specific parameters and requirements.

