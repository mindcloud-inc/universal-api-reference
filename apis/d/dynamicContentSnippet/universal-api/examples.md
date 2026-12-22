# Dynamic Content Snippet Universal API Examples

These examples use the MindCloud API key and Dynamic Content Snippet connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve URL Mappings

Retrieves URL mappings from Dynamic Content Snippet.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynamicContentSnippet/actions/retrieve-url-mappings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynamicContentSnippet/actions/retrieve-url-mappings/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "htmlContent": "string",
      "id": "string",
      "isPublished": true,
      "url": "https://example.com",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve URL Mappings action reference](actions/retrieve-url-mappings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dynamicContentSnippet/latest/actions/retrieve-url-mappings).

## Create or Update URL Mapping

Updates a URL mapping in Dynamic Content Snippet, or creates one if needed.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynamicContentSnippet/actions/create-or-update-url-mapping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/page",
    "htmlContent": "<div>Hello World</div>"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynamicContentSnippet/actions/create-or-update-url-mapping/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/page",
      "htmlContent": "<div>Hello World</div>"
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

See the full [Create or Update URL Mapping action reference](actions/create-or-update-url-mapping.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dynamicContentSnippet/latest/actions/create-or-update-url-mapping).
