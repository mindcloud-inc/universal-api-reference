# Verifalia Universal API Examples

These examples use the MindCloud API key and Verifalia connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Credits Balance

Retrieves the current credits balance from Verifalia.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/get-credits-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/get-credits-balance/run', {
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
      "creditPacks": 1,
      "freeCredits": 1,
      "freeCreditsResetIn": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Credits Balance action reference](actions/get-credits-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/verifalia/latest/actions/get-credits-balance).

## Activate Contact Method

Activates a contact method in Verifalia.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/activate-contact-method/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string",
    "contactMethodId": "string",
    "code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/activate-contact-method/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string",
      "contactMethodId": "string",
      "code": "string"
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

See the full [Activate Contact Method action reference](actions/activate-contact-method.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/verifalia/latest/actions/activate-contact-method).
