# <img src="https://images.mindcloud.co/apps/icons/images-17_1774902617638.jpeg" alt="Classe365 logo" width="28" height="28"> Classe365: Universal API

Classe365 is a school management platform and student information system for managing academics, students, staff, attendance, grading, invoicing, CRM, agents, and tasks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/classe365/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.classe365.com
- **Vendor API docs:** https://speca.io/classe365/academics

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Academic Sessions](actions/list-academic-sessions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classe365/actions/list-academic-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Academic Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Academic Item](actions/get-academic-item.md) | read | Retrieves an academic item from Classe365 by type and ID. |

### Academic Session

| Action | Operation | Description |
| --- | --- | --- |
| [List Academic Sessions](actions/list-academic-sessions.md) | read | Retrieves a list of academic sessions from Classe365. |

### Academic Structure

| Action | Operation | Description |
| --- | --- | --- |
| [Get Academic Structure](actions/get-academic-structure.md) | read | Retrieves the academic structure from Classe365. |

### Account Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Entries](actions/list-account-entries.md) | read | Retrieves a list of account entries from Classe365. |

### Admin

| Action | Operation | Description |
| --- | --- | --- |
| [List Admins](actions/list-admins.md) | read | Retrieves a list of admins from Classe365. |
| [Upsert Admin](actions/upsert-admin.md) | create | Creates or updates an admin in Classe365. |

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Agents](actions/list-agents.md) | read | Retrieves a list of agents from Classe365. |
| [Upsert Agent](actions/upsert-agent.md) | create | Creates or updates an agent in Classe365. |

### Assessment

| Action | Operation | Description |
| --- | --- | --- |
| [List Assessments](actions/list-assessments.md) | read | Retrieves a list of assessments from Classe365. |

### Assessment Score

| Action | Operation | Description |
| --- | --- | --- |
| [Get Multiple Student Assessment Scores](actions/get-multiple-student-assessment-scores.md) | read | Retrieves assessment scores for multiple students from Classe365. |
| [Get Student Assessment Scores](actions/get-student-assessment-scores.md) | read | Retrieves assessment scores for one student from Classe365. |
| [Get Subject Assessment Scores](actions/get-subject-assessment-scores.md) | read | Retrieves assessment scores for one subject from Classe365. |
| [Upsert Assessment Score](actions/upsert-assessment-score.md) | create | Creates or updates an assessment score in Classe365. |

### Attendance Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attendance by Date](actions/get-attendance-by-date.md) | read | Retrieves attendance data from Classe365 for a specific date. |
| [Get Attendance by Date (Linear View)](actions/get-attendance-by-date-linear-view.md) | read | Retrieves attendance data in linear view from Classe365. |
| [Get Attendance Data](actions/get-attendance-data.md) | read | Retrieves attendance data for students from Classe365. |
| [Upsert Attendance](actions/upsert-attendance.md) | create | Creates or updates attendance in Classe365. |

### Attendance Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attendance Settings](actions/get-attendance-settings.md) | read | Retrieves attendance configuration settings from Classe365. |

### Class

| Action | Operation | Description |
| --- | --- | --- |
| [Upsert Class](actions/upsert-class.md) | create | Creates or updates a class in Classe365. |

### Course Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Enroll Student in Course](actions/enroll-student-in-course.md) | create | Enrolls a student in a course in Classe365. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [Upsert Department](actions/upsert-department.md) | create | Creates or updates a department in Classe365. |

### Elective Subject Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Enroll Student in Elective Subject](actions/enroll-student-in-elective-subject.md) | create | Enrolls a student in an elective subject in Classe365. |

### Fee Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Fee Invoices](actions/list-fee-invoices.md) | read | Retrieves a list of fee invoices from Classe365. |

### Fee Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fee Records](actions/get-fee-records.md) | read | Retrieves fee, invoice, or payment records from Classe365. |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Submission](actions/get-form-submission.md) | read | Retrieves a form submission from Classe365. |
| [List Submissions](actions/list-submissions.md) | read | Retrieves a list of submissions from Classe365. |
| [Upsert Form Submission](actions/upsert-form-submission.md) | create | Creates or updates a form submission in Classe365. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Classe365. |

### Ledger Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledger Accounts](actions/list-ledger-accounts.md) | read | Retrieves a list of ledger accounts from Classe365. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Upsert Section](actions/upsert-section.md) | create | Creates or updates a section in Classe365. |

### Student

| Action | Operation | Description |
| --- | --- | --- |
| [List Students](actions/list-students.md) | read | Retrieves a list of students from Classe365. |
| [Upsert Student](actions/upsert-student.md) | create | Creates or updates a student in Classe365. |

### Student Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Student Attributes](actions/list-student-attributes.md) | read | Retrieves a list of student attributes from Classe365. |

### Student Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Total Student Count](actions/get-total-student-count.md) | read | Retrieves the total student count from Classe365. |

### Student Status

| Action | Operation | Description |
| --- | --- | --- |
| [Change Student Status](actions/change-student-status.md) | update | Updates a student's status in Classe365. |

### Student Subject Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update Student Subject Status](actions/update-student-subject-status.md) | update | Updates a student's subject status in Classe365. |

### Subject

| Action | Operation | Description |
| --- | --- | --- |
| [Upsert Subject](actions/upsert-subject.md) | create | Creates or updates a subject in Classe365. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Classe365. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Classe365. |

### Teacher

| Action | Operation | Description |
| --- | --- | --- |
| [List Teachers](actions/list-teachers.md) | read | Retrieves a list of teachers from Classe365. |
| [Upsert Teacher](actions/upsert-teacher.md) | create | Creates or updates a teacher in Classe365. |

