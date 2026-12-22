# <img src="https://images.mindcloud.co/apps/icons/edusign_1775762694309.png" alt="Edusign logo" width="28" height="28"> Edusign: Universal API

Manage attendance, documents, surveys, and training operations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/edusign/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://edusign.com
- **Vendor API docs:** https://developers.edusign.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get School](actions/get-school.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edusign/actions/get-school/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Attendance Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course Timestamps](actions/get-course-timestamps.md) | read | Retrieves course timestamps from Edusign. |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Create Course](actions/create-course.md) | create | Creates a new course in Edusign. |
| [Delete Course](actions/delete-course.md) | delete | Deletes an existing course from Edusign. |
| [Get Course By ID](actions/get-course-by-id.md) | read | Retrieves a course from Edusign by ID. |
| [Get Course ID By API ID](actions/get-course-id-by-api-id.md) | read | Retrieves a course ID from Edusign by API ID. |
| [Get Course PIN](actions/get-course-pin.md) | read | Retrieves a course PIN from Edusign. |
| [List Courses](actions/list-courses.md) | read | Retrieves courses from Edusign. |
| [Update Course](actions/update-course.md) | update | Updates an existing course in Edusign. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Using Base64](actions/create-document-using-base64.md) | create | Creates a new document in Edusign from Base64. |
| [Get Document By ID](actions/get-document-by-id.md) | read | Retrieves a document from Edusign by ID. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Edusign. |

### Document Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Templates](actions/list-document-templates.md) | read | Retrieves document templates from Edusign. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Edusign. |
| [List Events](actions/list-events.md) | read | Retrieves events from Edusign. |

### Professor

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Professor](actions/archive-professor.md) | delete | Archives an existing professor in Edusign. |
| [Create Professor](actions/create-professor.md) | create | Creates a new professor in Edusign. |
| [Get Professor By Email](actions/get-professor-by-email.md) | read | Finds a professor in Edusign by email address. |
| [Get Professor By ID](actions/get-professor-by-id.md) | read | Retrieves a professor from Edusign by ID. |
| [Get Professor ID By API ID](actions/get-professor-id-by-api-id.md) | read | Retrieves a professor ID from Edusign by API ID. |
| [List Professors](actions/list-professors.md) | read | Retrieves professors from Edusign. |
| [Update Professor](actions/update-professor.md) | update | Updates an existing professor in Edusign. |

### School

| Action | Operation | Description |
| --- | --- | --- |
| [Get School](actions/get-school.md) | read | Retrieves your school details from Edusign. |
| [Update School](actions/update-school.md) | update | Updates your school details in Edusign. |

### Student

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Student](actions/archive-student.md) | delete | Archives an existing student in Edusign. |
| [Create Student](actions/create-student.md) | create | Creates a new student in Edusign. |
| [Get Student By Email](actions/get-student-by-email.md) | read | Finds a student in Edusign by email address. |
| [Get Student By ID](actions/get-student-by-id.md) | read | Retrieves a student from Edusign by ID. |
| [Get Student ID By API ID](actions/get-student-id-by-api-id.md) | read | Retrieves a student ID from Edusign by API ID. |
| [List Students](actions/list-students.md) | read | Retrieves students from Edusign. |
| [List Students by IDs](actions/list-students-by-ids.md) | read | Retrieves students from Edusign by ID list. |
| [Update Student](actions/update-student.md) | update | Updates an existing student in Edusign. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey](actions/create-survey.md) | create | Creates a new survey in Edusign. |
| [Get Survey By ID](actions/get-survey-by-id.md) | read | Retrieves a survey from Edusign by ID. |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from Edusign. |

### Training

| Action | Operation | Description |
| --- | --- | --- |
| [Add Students Or Professors To Training](actions/add-students-or-professors-to-training.md) | create | Adds students or professors to a training in Edusign. |
| [Archive Training](actions/archive-training.md) | delete | Archives an existing training in Edusign. |
| [Create Training](actions/create-training.md) | create | Creates a new training in Edusign. |
| [Get Training](actions/get-training.md) | read | Retrieves a training from Edusign by ID. |
| [List Trainings](actions/list-trainings.md) | read | Retrieves trainings from Edusign. |
| [Update Training](actions/update-training.md) | update | Updates an existing training in Edusign. |

