# Raindrop Universal API Examples

These examples use the MindCloud API key and Raindrop connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Authenticated User



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-authenticated-user/run', {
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
      "result": true,
      "user": {
        "_id": 1,
        "avatar": "string",
        "email": "ava@example.com",
        "files": {
          "lastCheckPoint": "string",
          "size": 1,
          "used": 1
        },
        "fullName": "Ava Chen",
        "groups": [
          {}
        ],
        "lastAction": "string",
        "lastUpdate": "string",
        "lastVisit": "string",
        "name": "Ava Chen",
        "password": true,
        "pro": true,
        "registered": "string",
        "tfa": {
          "enabled": true
        }
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Authenticated User action reference](actions/get-authenticated-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/raindrop/latest/actions/get-authenticated-user).

## Add Highlight



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/add-highlight/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/add-highlight/run', {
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
      "item": {
        "_id": 1,
        "highlights": [
          {
            "_id": "string",
            "color": "string",
            "created": "string",
            "lastUpdate": "string",
            "note": "string",
            "text": "string"
          }
        ]
      },
      "result": true
    }
  ],
  "meta": {}
}
```

See the full [Add Highlight action reference](actions/add-highlight.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/raindrop/latest/actions/add-highlight).
