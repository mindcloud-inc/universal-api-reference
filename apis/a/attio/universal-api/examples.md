# Attio Universal API Examples

These examples use the MindCloud API key and Attio connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Objects

Retrieves objects from Attio.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/attio/actions/list-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/attio/actions/list-objects/run', {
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
      "apiSlug": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": {},
      "pluralNoun": "string",
      "singularNoun": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Objects action reference](actions/list-objects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/attio/latest/actions/list-objects).

## Assert List Entry by Parent

Creates or updates a list entry in Attio by parent record.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/attio/actions/assert-list-entry-by-parent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list": "string",
    "parentObject": "string",
    "parentRecordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/attio/actions/assert-list-entry-by-parent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "list": "string",
      "parentObject": "string",
      "parentRecordId": "string"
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "entryValues": {},
      "id": {},
      "parentObject": "string",
      "parentRecordId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Assert List Entry by Parent action reference](actions/assert-list-entry-by-parent.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/attio/latest/actions/assert-list-entry-by-parent).
