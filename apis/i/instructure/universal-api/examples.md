# Instructure Universal API Examples

These examples use the MindCloud API key and Instructure connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User

Retrieves the current user from Instructure Canvas.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-current-user/run', {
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
      "avatarUrl": "https://example.com",
      "createdAt": "string",
      "effectiveLocale": "string",
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "locale": "string",
      "name": "Ava Chen",
      "permissions": {},
      "shortName": "Ava Chen",
      "sortableName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Current User action reference](actions/get-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instructure/latest/actions/get-current-user).

## Add Course To Favorites

Adds a course to favorites in Instructure Canvas.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/add-course-to-favorites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/add-course-to-favorites/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "context_id": 1,
      "context_type": "string",
      "id": 1
    }
  ],
  "meta": {}
}
```

See the full [Add Course To Favorites action reference](actions/add-course-to-favorites.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instructure/latest/actions/add-course-to-favorites).
