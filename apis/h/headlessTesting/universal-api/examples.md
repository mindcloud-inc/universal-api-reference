# Headless Testing Universal API Examples

These examples use the MindCloud API key and Headless Testing connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Info

Retrieves user information from Headless Testing.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/headlessTesting/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/headlessTesting/actions/get-user-info/run', {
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
      "id": 1,
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User Info action reference](actions/get-user-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/headlessTesting/latest/actions/get-user-info).

## Add Tests To Suite

Adds tests to a codeless suite in Headless Testing.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/headlessTesting/actions/add-tests-to-suite/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "suiteId": "string",
    "test_ids": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/headlessTesting/actions/add-tests-to-suite/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "suiteId": "string",
      "test_ids": "string"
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
      "message": "string",
      "success": true,
      "suiteId": 1
    }
  ],
  "meta": {}
}
```

See the full [Add Tests To Suite action reference](actions/add-tests-to-suite.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/headlessTesting/latest/actions/add-tests-to-suite).
