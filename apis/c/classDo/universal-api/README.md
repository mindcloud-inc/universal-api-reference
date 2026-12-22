# <img src="https://images.mindcloud.co/apps/icons/class-do_1775063742041.png" alt="ClassDo logo" width="28" height="28"> ClassDo: Universal API

ClassDo GraphQL API integration for rooms, members, invitations, and recording workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/classDo/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.classdo.com
- **Vendor API docs:** https://developer.classdo.com/schema/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Rooms](actions/list-rooms.md):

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

## Actions (15)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Room Members](actions/add-room-members.md) | create | Adds members to a room in ClassDo. |
| [Create Room](actions/create-room.md) | create | Creates a new room in ClassDo. |
| [Delete Room](actions/delete-room.md) | delete | Deletes an existing room from ClassDo. |
| [Delete Room Member](actions/delete-room-member.md) | delete | Deletes an existing room member from ClassDo. |
| [Get Viewer](actions/get-viewer.md) | read | Retrieves the current viewer from ClassDo. |
| [List Organization Member Roles](actions/list-organization-member-roles.md) | read | Retrieves organization member roles from ClassDo. |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves organization member records from ClassDo. |
| [List Rooms](actions/list-rooms.md) | read | Retrieves a list of rooms from ClassDo. |
| [Lock Room](actions/lock-room.md) | update | Updates a room to locked in ClassDo. |
| [Search Recording Videos](actions/search-recording-videos.md) | read | Finds recording videos in ClassDo by search criteria. |
| [Send Invitation](actions/send-invitation.md) | create | Creates a new invitation in ClassDo. |
| [Start Recording](actions/start-recording.md) | update | Updates a recording to started in ClassDo. |
| [Stop Recording](actions/stop-recording.md) | update | Updates a recording to stopped in ClassDo. |
| [Unlock Room](actions/unlock-room.md) | update | Updates a room to unlocked in ClassDo. |
| [Update Organization Member](actions/update-organization-member.md) | update | Updates an organization member in ClassDo. |

