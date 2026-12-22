# Intelliprint Universal API Examples

These examples use the MindCloud API key and Intelliprint connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Backgrounds



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intelliprint/actions/list-backgrounds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intelliprint/actions/list-backgrounds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "data": [
        {}
      ],
      "has_more": true,
      "object": "string",
      "total_available": 1
    }
  ],
  "meta": {}
}
```

See the full [List Backgrounds action reference](actions/list-backgrounds.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/intelliprint/latest/actions/list-backgrounds).

## Create Background



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intelliprint/actions/create-background/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intelliprint/actions/create-background/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string"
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
      "account": "string",
      "created": 1,
      "file": {},
      "id": "string",
      "name": "Ava Chen",
      "object": "string",
      "pdf": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Background action reference](actions/create-background.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/intelliprint/latest/actions/create-background).
