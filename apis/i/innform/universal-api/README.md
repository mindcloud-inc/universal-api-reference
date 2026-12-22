# <img src="https://images.mindcloud.co/apps/icons/innform_1775152324434.png" alt="Innform logo" width="28" height="28"> Innform: Universal API

Innform: Manage learners, properties, groups, assignments, courses, and learning paths

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/innform/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.innform.io
- **Vendor API docs:** https://innform.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/innform/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Innform. |
| [Delete Group](actions/delete-group.md) | delete | Deletes a group from Innform. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Innform. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Innform. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Innform. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Courses](actions/list-courses.md) | read | Retrieves courses from Innform. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property](actions/create-property.md) | create | Creates a new property in Innform. |
| [Delete Property](actions/delete-property.md) | delete | Deletes a property from Innform. |
| [Get Property](actions/get-property.md) | read | Retrieves a property from Innform. |
| [List Properties](actions/list-properties.md) | read | Retrieves properties from Innform. |
| [Update Property](actions/update-property.md) | update | Updates an existing property in Innform. |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [List Learning Paths](actions/list-learning-paths.md) | read | Retrieves learning paths from Innform. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Innform by ID or email. |
| [Freeze User](actions/freeze-user.md) | update | Freezes a user in Innform by ID or email. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Innform by ID or email. |
| [Invite User](actions/invite-user.md) | create | Invites a new user to Innform. |
| [List Users](actions/list-users.md) | read | Retrieves users from Innform. |
| [Unfreeze User](actions/unfreeze-user.md) | update | Unfreezes a user in Innform by ID or email. |
| [Update User](actions/update-user.md) | update | Updates a user in Innform by ID or email. |

### Viewer Assignments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assignment](actions/create-assignment.md) | create | Assigns a training item to a user in Innform. |
| [Delete Assignment](actions/delete-assignment.md) | delete | Deletes an assignment from Innform. |
| [List Assignments](actions/list-assignments.md) | read | Retrieves assignments from Innform. |

