# <img src="https://images.mindcloud.co/apps/icons/thinkific_1773159491536.png" alt="Thinkific logo" width="28" height="28"> Thinkific: Universal API

Manage Thinkific courses, users, enrollments, and commerce data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/thinkific/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.thinkific.com
- **Vendor API docs:** https://developers.thinkific.com/api/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course](actions/get-course.md) | read | Retrieves a course record from Thinkific. |
| [List Courses](actions/list-courses.md) | read | Retrieves course records from Thinkific. |

### Course Review

| Action | Operation | Description |
| --- | --- | --- |
| [Create Course Review](actions/create-course-review.md) | create | Creates a new course review in Thinkific. |
| [List Course Reviews](actions/list-course-reviews.md) | read | Retrieves course review records from Thinkific. |

### Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Enrollment](actions/create-enrollment.md) | create | Creates a new enrollment in Thinkific. |
| [Get Enrollment](actions/get-enrollment.md) | read | Retrieves an enrollment record from Thinkific. |
| [List Enrollments](actions/list-enrollments.md) | read | Retrieves enrollment records from Thinkific. |
| [Update Enrollment](actions/update-enrollment.md) | update | Updates an existing enrollment in Thinkific. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Thinkific. |
| [Get Group](actions/get-group.md) | read | Retrieves a group record from Thinkific. |
| [List Groups](actions/list-groups.md) | read | Retrieves group records from Thinkific. |

### Instructor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Instructor](actions/create-instructor.md) | create | Creates a new instructor in Thinkific. |
| [Get Instructor](actions/get-instructor.md) | read | Retrieves an instructor record from Thinkific. |
| [List Instructors](actions/list-instructors.md) | read | Retrieves instructor records from Thinkific. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order record from Thinkific. |
| [List Orders](actions/list-orders.md) | read | Retrieves order records from Thinkific. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product record from Thinkific. |
| [List Products](actions/list-products.md) | read | Retrieves product records from Thinkific. |

### Site Script

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site Script](actions/create-site-script.md) | create | Creates a new site script in Thinkific. |
| [List Site Scripts](actions/list-site-scripts.md) | read | Retrieves site script records from Thinkific. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Thinkific. |
| [Get User](actions/get-user.md) | read | Retrieves a user record from Thinkific. |
| [List Users](actions/list-users.md) | read | Retrieves user records from Thinkific. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Thinkific. |

