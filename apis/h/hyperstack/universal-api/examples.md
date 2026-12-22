# Hyperstack Certificates Universal API Examples

These examples use the MindCloud API key and Hyperstack Certificates connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Authenticate



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/authenticate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/authenticate/run', {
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
      "accountId": "string",
      "accountName": "Ava Chen",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Authenticate action reference](actions/authenticate.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hyperstack/latest/actions/authenticate).

## Create Credential Group



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/create-credential-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blockchain": true,
    "description": "string",
    "does_expire": true,
    "group_code": "string",
    "tags": {},
    "title": "string",
    "url": "https://example.com",
    "validity": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/create-credential-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blockchain": true,
      "description": "string",
      "does_expire": true,
      "group_code": "string",
      "tags": {},
      "title": "string",
      "url": "https://example.com",
      "validity": 1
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
      "group_key": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Create Credential Group action reference](actions/create-credential-group.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hyperstack/latest/actions/create-credential-group).
