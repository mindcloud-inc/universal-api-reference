# Typless Universal API Examples

These examples use the MindCloud API key and Typless connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Awaiting Poll Extractions



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typless/actions/list-awaiting-poll-extractions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typless/actions/list-awaiting-poll-extractions/run', {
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
      "extraction_ids": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Awaiting Poll Extractions action reference](actions/list-awaiting-poll-extractions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/typless/latest/actions/list-awaiting-poll-extractions).

## Add Document



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typless/actions/add-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "learning_fields": {},
    "file_name": "Ava Chen",
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typless/actions/add-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "learning_fields": {},
      "file_name": "Ava Chen",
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
      "details": [
        "string"
      ],
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Document action reference](actions/add-document.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/typless/latest/actions/add-document).
