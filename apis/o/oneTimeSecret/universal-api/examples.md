# One-Time Secret Universal API Examples

These examples use the MindCloud API key and One-Time Secret connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Receipts

Retrieves recent secret receipts from One-Time Secret.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneTimeSecret/actions/v2-list-receipts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneTimeSecret/actions/v2-list-receipts/run', {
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
      "count": 1,
      "details": {},
      "records": [
        {}
      ],
      "shrimp": "string",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Receipts action reference](actions/v2-list-receipts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/oneTimeSecret/latest/actions/v2-list-receipts).

## Conceal Secret

Creates a new secret from provided content in One-Time Secret.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneTimeSecret/actions/v2-conceal-secret/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "secret.shareDomain": "us.onetimesecret.com",
    "secret.secret": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneTimeSecret/actions/v2-conceal-secret/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "secret.shareDomain": "us.onetimesecret.com",
      "secret.secret": "string"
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
      "details": {},
      "record": {},
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Conceal Secret action reference](actions/v2-conceal-secret.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/oneTimeSecret/latest/actions/v2-conceal-secret).
