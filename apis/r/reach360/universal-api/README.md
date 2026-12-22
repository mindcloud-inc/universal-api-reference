# <img src="https://images.mindcloud.co/apps/icons/reach360_1773945594766.png" alt="Reach360 logo" width="28" height="28"> Reach360: Universal API

Manage Reach360 learners, groups, enrollments, and reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reach360/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.articulate.com/360/reach
- **Vendor API docs:** https://www.articulatesupport.com/article/Reach-360-API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reach360/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [List User Favorites](actions/list-user-favorites.md) | read | Retrieves a user's favorite items from Reach360. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Learning Path](actions/get-learning-path.md) | read | Retrieves a learning path from Reach360 by ID. |
| [List Learning Paths](actions/list-learning-paths.md) | read | Retrieves all learning paths from Reach360. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Reach360. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Reach360 by ID. |
| [List Groups](actions/list-groups.md) | read | Retrieves all groups from Reach360. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Reach360. |
| [List User Groups](actions/list-user-groups.md) | read | Retrieves all groups for a Reach360 user. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Reach360. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invitation](actions/create-invitation.md) | create | Creates a new invitation in Reach360. |
| [Delete Invitation](actions/delete-invitation.md) | delete | Deletes an existing invitation from Reach360. |
| [Get Invitation](actions/get-invitation.md) | read | Retrieves an invitation from Reach360 by ID. |
| [List Invitations](actions/list-invitations.md) | read | Retrieves all invitations from Reach360. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course](actions/get-course.md) | read | Retrieves a course from Reach360 by ID. |
| [List Courses](actions/list-courses.md) | read | Retrieves all courses from Reach360. |
| [List Learning Path Courses](actions/list-learning-path-courses.md) | read | Retrieves all courses in a Reach360 learning path. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Group](actions/add-user-to-group.md) | create | Adds a user to a Reach360 group. |
| [Enroll Group In Course](actions/enroll-group-in-course.md) | create | Enrolls a group in a Reach360 course. |
| [Enroll Group In Learning Path](actions/enroll-group-in-learning-path.md) | create | Enrolls a group in a Reach360 learning path. |
| [Enroll User In Course](actions/enroll-user-in-course.md) | create | Enrolls a user in a Reach360 course. |
| [Enroll User In Learning Path](actions/enroll-user-in-learning-path.md) | create | Enrolls a user in a Reach360 learning path. |
| [Import Course Completion](actions/import-course-completion.md) | create | Imports a user's course completion into Reach360. |
| [Remove User From Group](actions/remove-user-from-group.md) | delete | Removes a user from a Reach360 group. |
| [Unenroll Group From Course](actions/unenroll-group-from-course.md) | delete | Removes a group from a Reach360 course. |
| [Unenroll Group From Learning Path](actions/unenroll-group-from-learning-path.md) | delete | Removes a group from a Reach360 learning path. |
| [Unenroll User From Course](actions/unenroll-user-from-course.md) | delete | Removes a user from a Reach360 course. |
| [Unenroll User From Learning Path](actions/unenroll-user-from-learning-path.md) | delete | Removes a user from a Reach360 learning path. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Report](actions/get-activity-report.md) | read | Retrieves the activity report from Reach360. |
| [Get Course Report](actions/get-course-report.md) | read | Retrieves a course report from Reach360. |
| [Get Learner Report](actions/get-learner-report.md) | read | Retrieves a learner report from Reach360 by user. |
| [Get Learning Path Courses Report](actions/get-learning-path-courses-report.md) | read | Retrieves a learning path courses report from Reach360. |
| [Get Learning Path Learners Report](actions/get-learning-path-learners-report.md) | read | Retrieves a learning path learners report from Reach360. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves all users from Reach360. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Reach360. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Reach360 by ID. |
| [List Group Users](actions/list-group-users.md) | read | Retrieves all users in a Reach360 group. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Reach360. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Reach360. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Reach360 by ID. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhooks from Reach360. |

