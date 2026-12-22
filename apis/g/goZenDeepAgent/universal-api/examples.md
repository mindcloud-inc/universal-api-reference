# GoZen DeepAgent Universal API Examples

These examples use the MindCloud API key and GoZen DeepAgent connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Profile

Retrieves your GoZen DeepAgent user profile.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goZenDeepAgent/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goZenDeepAgent/actions/get-profile/run', {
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
      "email": "ava@example.com",
      "tenantId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Profile action reference](actions/get-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goZenDeepAgent/latest/actions/get-profile).

## Register Webhook

Registers a webhook in GoZen DeepAgent.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goZenDeepAgent/actions/register-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "knowledgebaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goZenDeepAgent/actions/register-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "knowledgebaseId": "string"
    }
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
      "integrationId": "string",
      "knowledgebaseId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Register Webhook action reference](actions/register-webhook.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goZenDeepAgent/latest/actions/register-webhook).
