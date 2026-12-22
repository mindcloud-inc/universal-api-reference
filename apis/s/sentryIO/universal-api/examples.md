# Sentry IO Universal API Examples

These examples use the MindCloud API key and Sentry IO connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Your Organizations

Retrieves your organizations from Sentry IO.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-your-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-your-organizations/run', {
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
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "links": {},
      "name": "Ava Chen",
      "slug": "string",
      "status": {}
    }
  ],
  "meta": {}
}
```

See the full [List Your Organizations action reference](actions/list-your-organizations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sentryIO/latest/actions/list-your-organizations).

## Update Issue

Updates an existing issue in Sentry IO.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/update-issue/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationIdOrSlug": "my-org",
    "issueId": "123456789"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/update-issue/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationIdOrSlug": "my-org",
      "issueId": "123456789"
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
      "assignedTo": {},
      "id": "string",
      "isBookmarked": true,
      "isSubscribed": true,
      "shortId": "string",
      "status": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Update Issue action reference](actions/update-issue.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sentryIO/latest/actions/update-issue).
