# ClassDo Universal API Examples

These examples use the MindCloud API key and ClassDo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Rooms

Retrieves a list of rooms from ClassDo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classDo/actions/list-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListRooms { viewer { rooms(input: { first: 20, orderBy: createdAt_DESC }) { edges { node { id name } } } } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classDo/actions/list-rooms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListRooms { viewer { rooms(input: { first: 20, orderBy: createdAt_DESC }) { edges { node { id name } } } } }"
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
      "data": {
        "viewer": {
          "rooms": {
            "edges": [
              {
                "node": {
                  "id": "string",
                  "name": "Ava Chen"
                }
              }
            ]
          }
        }
      },
      "errors": [
        {
          "message": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Rooms action reference](actions/list-rooms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/classDo/latest/actions/list-rooms).

## Add Room Members

Adds members to a room in ClassDo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classDo/actions/add-room-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "mutation AddRoomMembers { addRoomMembers(data: { roomId: \"ROOM_ID\", userIds: [\"USER_ID\"] }) { id } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classDo/actions/add-room-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "mutation AddRoomMembers { addRoomMembers(data: { roomId: \"ROOM_ID\", userIds: [\"USER_ID\"] }) { id } }"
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
      "data": {
        "addRoomMembers": {
          "id": "string"
        }
      },
      "errors": [
        {
          "message": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Room Members action reference](actions/add-room-members.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/classDo/latest/actions/add-room-members).
