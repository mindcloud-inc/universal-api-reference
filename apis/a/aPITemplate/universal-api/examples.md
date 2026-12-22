# API Template Universal API Examples

These examples use the MindCloud API key and API Template connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Query Account Information

Retrieves account information from API Template.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPITemplate/actions/query-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aPITemplate/actions/query-account-information/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Query Account Information action reference](actions/query-account-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aPITemplate/latest/actions/query-account-information).

## Create Image

Creates an image in API Template.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPITemplate/actions/create-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aPITemplate/actions/create-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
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

See the full [Create Image action reference](actions/create-image.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aPITemplate/latest/actions/create-image).
