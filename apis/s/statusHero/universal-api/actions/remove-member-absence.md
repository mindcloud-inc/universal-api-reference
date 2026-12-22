# Status Hero: Remove member absence



```
POST https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/remove-member-absence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Status Hero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/remove-member-absence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1e1a64b7-54e0-4f5f-a492-7edc28c86094",
    "date": "2026-12-31"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/remove-member-absence/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1e1a64b7-54e0-4f5f-a492-7edc28c86094",
      "date": "2026-12-31"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The member ID or slug for the absence to remove. Example: `1e1a64b7-54e0-4f5f-a492-7edc28c86094`. |
| `date` | string | yes | Absence date in YYYY-MM-DD format. Example: `2026-12-31`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native Status Hero API, this operation is `DELETE /member_absences/:id/:date` (base URL `https://service.statushero.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-member-absence.md) for the provider-specific parameters and requirements.

