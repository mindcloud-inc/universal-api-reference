# GitScrum Universal API Examples

These examples use the MindCloud API key and GitScrum connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Verify Authentication

Retrieves the authenticated GitScrum account details.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/verify-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/verify-authentication/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "country_id": 1,
      "created_at": {},
      "email_offers": true,
      "email_product_updates": true,
      "email_weekly": true,
      "headline": "string",
      "id": 1,
      "language": "string",
      "location": "string",
      "name": "Ava Chen",
      "onboarding_completed": true,
      "onboarding_started": true,
      "presence_status": "string",
      "theme": "string",
      "timezone_id": 1,
      "timezone_name": "Ava Chen",
      "username": "Ava Chen",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Verify Authentication action reference](actions/verify-authentication.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gitScrum/latest/actions/verify-authentication).
