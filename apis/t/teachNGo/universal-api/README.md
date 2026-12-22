# <img src="https://images.mindcloud.co/apps/icons/id-vqzy-b042-logos_1774039988735.jpeg" alt="Teach 'n Go logo" width="28" height="28"> Teach 'n Go: Universal API

Manage students, classes, attendance, payments, and prospects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teachNGo/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.teachngo.com
- **Vendor API docs:** https://intercom.help/teach-n-go/en/collections/3322148-integrations-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Students](actions/list-students.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/list-students/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Student Behaviours](actions/list-student-behaviours.md) | read | Retrieves student behaviour records from Teach 'n Go. |

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [List Lessons](actions/list-lessons.md) | read | Retrieves lessons from a Teach 'n Go course. |

### Attendance Records

| Action | Operation | Description |
| --- | --- | --- |
| [List Student Attendance](actions/list-student-attendance.md) | read | Retrieves student attendance records from Teach 'n Go. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Student](actions/create-student.md) | create | Creates a new student in Teach 'n Go. |
| [List Students](actions/list-students.md) | read | Retrieves students from Teach 'n Go. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Receipts](actions/list-receipts.md) | read | Retrieves receipts from Teach 'n Go. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Courses](actions/list-courses.md) | read | Retrieves courses from Teach 'n Go. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prospect](actions/create-prospect.md) | create | Creates a new prospect in Teach 'n Go. |
| [List Prospects](actions/list-prospects.md) | read | Retrieves prospects from Teach 'n Go. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Add Student Note](actions/add-student-note.md) | create | Creates a student note in Teach 'n Go. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Enrol Prospect in Lesson](actions/enrol-prospect-in-lesson.md) | create | Enrols a prospect in a Teach 'n Go lesson. |
| [Enroll Student in Class](actions/enroll-student-in-class.md) | create | Enrolls a student in a Teach 'n Go class. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from Teach 'n Go. |

