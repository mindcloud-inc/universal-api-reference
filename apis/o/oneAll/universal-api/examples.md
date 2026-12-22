# OneAll Universal API Examples

These examples use the MindCloud API key and OneAll connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Users

Retrieves all site users from OneAll.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneAll/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneAll/actions/list-users/run', {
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
      "response": {
        "request": {
          "date": "2026-05-07T12:00:00.000Z",
          "resource": "string",
          "status": {
            "code": 1,
            "flag": "string",
            "info": "string"
          }
        },
        "result": {
          "data": {
            "users": {
              "count": 1,
              "pagination": {
                "currentPage": 1,
                "entriesPerPage": 1,
                "order": {
                  "direction": "string",
                  "field": "string"
                },
                "totalEntries": 1,
                "totalPages": 1
              }
            }
          }
        }
      }
    }
  ],
  "meta": {}
}
```

See the full [List Users action reference](actions/list-users.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/oneAll/latest/actions/list-users).

## Cast Vote

Casts a LoudVoice vote in OneAll.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneAll/actions/cast-vote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authorToken": "string",
    "commentToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneAll/actions/cast-vote/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authorToken": "string",
      "commentToken": "string"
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

See the full [Cast Vote action reference](actions/cast-vote.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/oneAll/latest/actions/cast-vote).
