# Flotiq Universal API Examples

These examples use the MindCloud API key and Flotiq connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Auth Context

Retrieves your current Flotiq authentication context.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flotiq/actions/get-auth-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flotiq/actions/get-auth-context/run', {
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
      "organization": {},
      "space": {},
      "user": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Auth Context action reference](actions/get-auth-context.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flotiq/latest/actions/get-auth-context).

## Archive Content Object

Archives a content object in Flotiq.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flotiq/actions/archive-content-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flotiq/actions/archive-content-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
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
  "data": [],
  "meta": {}
}
```

See the full [Archive Content Object action reference](actions/archive-content-object.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flotiq/latest/actions/archive-content-object).
