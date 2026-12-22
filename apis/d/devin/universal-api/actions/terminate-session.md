# Devin: Terminate Session

Deletes an existing session from Devin.

```
POST https://connect.mindcloud.co/v2/universal/apps/devin/actions/terminate-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Devin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devin/actions/terminate-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "devinId": "string",
    "orgId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/devin/actions/terminate-session/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "devinId": "string",
      "orgId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `devinId` | string | yes | Session ID prefixed with devin-. |
| `orgId` | string | yes | Devin organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": 1,
      "is_archived": true,
      "org_id": "string",
      "session_id": "string",
      "status": "string",
      "status_detail": "string",
      "title": "string",
      "updated_at": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number | Creation timestamp. |
| `is_archived` | boolean | Whether the session is archived. |
| `org_id` | string | Organization ID. |
| `session_id` | string | Devin session ID. |
| `status` | string | Session status. |
| `status_detail` | string | Detailed session status. |
| `title` | string | Session title. |
| `updated_at` | number | Update timestamp. |
| `url` | string | Devin session URL. |

## Native endpoint

Through the native Devin API, this operation is `DELETE /v3/organizations/:org_id/sessions/:devin_id` (base URL `https://api.devin.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/terminate-session.md) for the provider-specific parameters and requirements.

