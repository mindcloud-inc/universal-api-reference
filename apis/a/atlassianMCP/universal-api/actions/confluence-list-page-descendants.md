# Atlassian MCP: Confluence - List Page Descendants

Retrieves descendant pages for a Confluence page.

```
POST https://connect.mindcloud.co/v2/universal/apps/atlassianMCP/actions/confluence-list-page-descendants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atlassian MCP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atlassianMCP/actions/confluence-list-page-descendants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionId": "string",
    "cloudId": "string",
    "pageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atlassianMCP/actions/confluence-list-page-descendants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionId": "string",
      "cloudId": "string",
      "pageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionId` | string | yes | MCP session ID returned by Atlassian MCP - Initialize Session. |
| `cloudId` | string | yes | Atlassian cloud ID for the target site. |
| `pageId` | string | yes | Confluence page ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Atlassian MCP API returns.

## Native endpoint

Through the native Atlassian MCP API, this operation is `POST /mcp` (base URL `https://mcp.atlassian.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/confluence-list-page-descendants.md) for the provider-specific parameters and requirements.

