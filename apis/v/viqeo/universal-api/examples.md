# Viqeo Universal API Examples

These examples use the MindCloud API key and Viqeo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Projects

Retrieves all project records from Viqeo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viqeo/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viqeo/actions/list-projects/run', {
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
      "id": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Projects action reference](actions/list-projects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/viqeo/latest/actions/list-projects).

## Authenticate Project User

Authenticates a project user in Viqeo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viqeo/actions/authenticate-project-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viqeo/actions/authenticate-project-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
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
  "data": [
    {
      "token": "string"
    }
  ],
  "meta": {}
}
```

See the full [Authenticate Project User action reference](actions/authenticate-project-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/viqeo/latest/actions/authenticate-project-user).
