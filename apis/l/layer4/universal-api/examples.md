# Layer4 Universal API Examples

These examples use the MindCloud API key and Layer4 connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Wallets

Retrieves wallets from Layer4.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-wallets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-wallets/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {},
      "workspace": {}
    }
  ],
  "meta": {}
}
```

See the full [List Wallets action reference](actions/list-wallets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/layer4/latest/actions/list-wallets).

## Async Create Record

Creates a new record asynchronously in a Layer4 bucket.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/layer4/actions/async-create-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucketId": "string",
    "data": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/layer4/actions/async-create-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bucketId": "string",
      "data": "string"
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
      "bucketId": "string",
      "createdAt": "string",
      "files": [
        {}
      ],
      "id": "string",
      "payload": {},
      "recordId": "string",
      "status": "string",
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

See the full [Async Create Record action reference](actions/async-create-record.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/layer4/latest/actions/async-create-record).
