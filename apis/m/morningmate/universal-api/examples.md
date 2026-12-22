# Morningmate Universal API Examples

These examples use the MindCloud API key and Morningmate connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Employees

Retrieves employees from Morningmate.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/search-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/search-employees/run', {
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
      "cellPhoneNumber": "string",
      "companyPhoneNumber": "string",
      "divisionCode": "string",
      "divisionId": "string",
      "divisionName": "Ava Chen",
      "email": "ava@example.com",
      "fullname": "Ava Chen",
      "inttId": "string",
      "responsibility": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Employees action reference](actions/search-employees.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/morningmate/latest/actions/search-employees).

## Create Post

Creates a post in a Morningmate project.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/create-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "registerId": "string",
    "title": "string",
    "contents": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/create-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "registerId": "string",
      "title": "string",
      "contents": "string"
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
      "postId": "string",
      "projectId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Post action reference](actions/create-post.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/morningmate/latest/actions/create-post).
