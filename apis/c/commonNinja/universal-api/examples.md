# Common Ninja Universal API Examples

These examples use the MindCloud API key and Common Ninja connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Details

Retrieves user details from Common Ninja.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-user-details/run', {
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
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get User Details action reference](actions/get-user-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/commonNinja/latest/actions/get-user-details).

## Create Widget

Creates a widget in Common Ninja.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/create-widget/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "status": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/create-widget/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "status": "string",
      "type": "string"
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
      "created": "2026-05-07T12:00:00.000Z",
      "data": {},
      "description": "string",
      "editorUrl": "https://example.com",
      "embedCode": {},
      "id": "string",
      "modelVersion": 1,
      "name": "Ava Chen",
      "previewImage": "string",
      "projectId": "string",
      "slug": "string",
      "status": "string",
      "type": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [Create Widget action reference](actions/create-widget.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/commonNinja/latest/actions/create-widget).
