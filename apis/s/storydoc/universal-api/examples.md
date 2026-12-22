# Storydoc Universal API Examples

These examples use the MindCloud API key and Storydoc connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Details

Retrieves account details from Storydoc.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storydoc/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storydoc/actions/get-account-details/run', {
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
      "orgId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Account Details action reference](actions/get-account-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/storydoc/latest/actions/get-account-details).

## Create Story Version

Creates a new story version in Storydoc.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storydoc/actions/create-story-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storyId": "string",
    "senderEmail": "ava@example.com",
    "data": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storydoc/actions/create-story-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storyId": "string",
      "senderEmail": "ava@example.com",
      "data": {}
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
      "editorUrl": "https://example.com",
      "shortUrl": "https://example.com",
      "url": "https://example.com",
      "versionId": "string",
      "versionUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Story Version action reference](actions/create-story-version.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/storydoc/latest/actions/create-story-version).
