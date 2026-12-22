# Chroma Vector Store Universal API Examples

These examples use the MindCloud API key and Chroma Vector Store connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Identity

Retrieves user identity details from Chroma.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chromaVectorStore/actions/get-user-identity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chromaVectorStore/actions/get-user-identity/run', {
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
      "databases": [
        "string"
      ],
      "tenant": "string",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User Identity action reference](actions/get-user-identity.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/chromaVectorStore/latest/actions/get-user-identity).

## Create Collection

Creates a new collection in Chroma.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chromaVectorStore/actions/create-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "database": "string",
    "name": "Ava Chen",
    "tenant": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chromaVectorStore/actions/create-collection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "database": "string",
      "name": "Ava Chen",
      "tenant": "string"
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
      "configuration_json": {},
      "database": "string",
      "dimension": 1,
      "id": "string",
      "log_position": 1,
      "metadata": {},
      "name": "Ava Chen",
      "schema": {},
      "tenant": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Collection action reference](actions/create-collection.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/chromaVectorStore/latest/actions/create-collection).
