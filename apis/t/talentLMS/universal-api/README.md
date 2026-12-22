# <img src="https://images.mindcloud.co/apps/icons/icon-256x256_1773414148374.png" alt="TalentLMS logo" width="28" height="28"> TalentLMS: Universal API

TalentLMS: Manage users, courses, groups, branches, and enrollments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/talentLMS/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.talentlms.com
- **Vendor API docs:** https://documenter.getpostman.com/view/31867199/2sAY548Kou

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Branch](actions/create-branch.md) | create | Creates a new branch in TalentLMS. |
| [Delete Branch](actions/delete-branch.md) | delete | Deletes an existing branch from TalentLMS. |
| [Get Branch](actions/get-branch.md) | read | Retrieves a branch from a TalentLMS domain. |
| [List Branches](actions/list-branches.md) | read | Retrieves branches from a TalentLMS domain. |

### Branchcourse

| Action | Operation | Description |
| --- | --- | --- |
| [Add Course to Branch](actions/add-course-to-branch.md) | create | Adds a course to a branch in TalentLMS. |
| [Remove Course from Branch](actions/remove-course-from-branch.md) | delete | Removes a course from a branch in TalentLMS. |

### Branchuser

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Branch](actions/add-user-to-branch.md) | create | Adds a user to a branch in TalentLMS. |
| [Remove User from Branch](actions/remove-user-from-branch.md) | delete | Removes a user from a branch in TalentLMS. |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Create Course](actions/create-course.md) | create | Creates a new course in TalentLMS. |
| [Delete Course](actions/delete-course.md) | delete | Deletes an existing course from TalentLMS. |
| [Get Course](actions/get-course.md) | read | Retrieves a course from a TalentLMS domain. |
| [List Courses](actions/list-courses.md) | read | Retrieves courses from a TalentLMS domain. |

### Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Enroll User to Course](actions/enroll-user-to-course.md) | create | Enrolls a user in a course in TalentLMS. |
| [Remove User from Course](actions/remove-user-from-course.md) | delete | Removes a user from a course in TalentLMS. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in TalentLMS. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from TalentLMS. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from a TalentLMS domain. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from a TalentLMS domain. |

### Groupmembership

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Group](actions/add-user-to-group.md) | create | Adds a user to a group in TalentLMS. |
| [Remove User from Group](actions/remove-user-from-group.md) | delete | Removes a user from a group in TalentLMS. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in TalentLMS. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from TalentLMS. |
| [Get User](actions/get-user.md) | read | Retrieves a user from a TalentLMS domain. |
| [List Users](actions/list-users.md) | read | Retrieves users from a TalentLMS domain. |
| [Update User](actions/update-user.md) | update | Updates an existing user in TalentLMS. |

