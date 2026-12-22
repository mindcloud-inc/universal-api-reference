# WotNot Universal API Examples

These examples use the MindCloud API key and WotNot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Bots

Retrieves bots from WotNot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/list-bots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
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
      "bots": [
        {}
      ],
      "ok": true
    }
  ],
  "meta": {}
}
```

See the full [List Bots action reference](actions/list-bots.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wotNot/latest/actions/list-bots).

## Add Knowledge Base Domain Source

Adds a domain source to a WotNot knowledge base.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/add-knowledge-base-domain-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgeBaseId": 1,
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/add-knowledge-base-domain-source/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgeBaseId": 1,
      "url": "https://example.com"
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
      "domain_id": 1,
      "ok": true,
      "request_id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Knowledge Base Domain Source action reference](actions/add-knowledge-base-domain-source.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wotNot/latest/actions/add-knowledge-base-domain-source).
