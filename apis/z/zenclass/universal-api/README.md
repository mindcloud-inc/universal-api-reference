# <img src="https://images.mindcloud.co/apps/icons/zenclass_1776781044624.png" alt="Zenclass logo" width="28" height="28"> Zenclass: Universal API

Manage Zenclass schools, students, enrollments, and access links

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zenclass/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zenclass.ru
- **Vendor API docs:** https://docs.zenclass.ru

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get school](actions/get-school.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenclass/actions/get-school/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Auto Login Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create auto login link](actions/create-auto-login-link.md) | create | Creates a one-click login link in Zenclass. |

### Course Access

| Action | Operation | Description |
| --- | --- | --- |
| [Change course tariff](actions/change-course-tariff.md) | update | Updates a student's course tariff in Zenclass. |
| [Change course validity](actions/change-course-validity.md) | update | Updates a student's course access end date in Zenclass. |
| [Confirm course application](actions/confirm-course-application.md) | update | Confirms a student's application to a Zenclass course. |
| [Decline course application](actions/decline-course-application.md) | update | Declines a student's application to a Zenclass course. |
| [Enroll student in course](actions/enroll-student-in-course.md) | create | Enrolls an existing student in a Zenclass course. |
| [Expel student from course](actions/expel-student-from-course.md) | update | Expels a student from a Zenclass course. |
| [Grant full course access](actions/grant-full-course-access.md) | update | Grants a student full access to a Zenclass course. |
| [Reinstate student to course](actions/reinstate-student-to-course.md) | update | Reinstates a student in a Zenclass course. |
| [Reset course tariff](actions/reset-course-tariff.md) | update | Resets a student's course tariff in Zenclass. |

### School

| Action | Operation | Description |
| --- | --- | --- |
| [Get school](actions/get-school.md) | read | Retrieves your school details from Zenclass. |

### Student

| Action | Operation | Description |
| --- | --- | --- |
| [Create student](actions/create-student.md) | create | Creates a new student profile in Zenclass. |
| [Delete student](actions/delete-student.md) | delete | Deletes an existing student profile from Zenclass. |
| [Expel student from school](actions/expel-student-from-school.md) | update | Expels a student from your Zenclass school. |
| [Reinstate student to school](actions/reinstate-student-to-school.md) | update | Reinstates a student in your Zenclass school. |
| [Update student](actions/update-student.md) | update | Updates an existing student profile in Zenclass. |

