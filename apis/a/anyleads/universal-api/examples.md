# Anyleads Universal API Examples

These examples use the MindCloud API key and Anyleads connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Verify Email State

Retrieves email verification status from Anyleads.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anyleads/actions/verify-email-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anyleads/actions/verify-email-state/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Verify Email State action reference](actions/verify-email-state.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/anyleads/latest/actions/verify-email-state).

## Add Domain Unsubscribe

Creates a domain unsubscribe entry in Anyleads.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anyleads/actions/add-domain-unsubscribe/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anyleads/actions/add-domain-unsubscribe/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Domain Unsubscribe action reference](actions/add-domain-unsubscribe.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/anyleads/latest/actions/add-domain-unsubscribe).
