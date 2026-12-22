# <img src="https://images.mindcloud.co/apps/icons/idh-ociit5o-logos_1774986139812.png" alt="EducateMe logo" width="28" height="28"> EducateMe: Universal API

Create courses, train learners, and track learning progress

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/educateMe/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.educate-me.co/
- **Vendor API docs:** https://edme.notion.site/API-integration-v0-2-ef33641eb7f24fa9a6efb969c1f2928f

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in EducateMe. |
| [Delete Activity](actions/delete-activity.md) | delete | Deletes an existing activity from EducateMe. |
| [List Course Activities](actions/list-course-activities.md) | read | Lists course activities in EducateMe. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in EducateMe. |

### Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [List Learners' Assignments by Course](actions/list-learners-assignments-by-course.md) | read | Lists learner assignments for a course in EducateMe. |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Create Course](actions/create-course.md) | create | Creates a new course in EducateMe. |
| [Delete Course](actions/delete-course.md) | delete | Deletes an existing course from EducateMe. |
| [List Courses](actions/list-courses.md) | read | Lists courses in EducateMe. |

### Feedback Note

| Action | Operation | Description |
| --- | --- | --- |
| [Export Feedback Notes](actions/export-feedback-notes.md) | read | Exports feedback notes from EducateMe. |

### Feedback Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Export Feedback Reactions](actions/export-feedback-reactions.md) | read | Exports feedback reactions from EducateMe. |

### Learner

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Learner from Workspace](actions/delete-learner-from-workspace.md) | delete | Deletes an existing learner from EducateMe. |
| [Update Learner Suspension Status](actions/update-learner-suspension-status.md) | update | Updates a learner's suspension status in EducateMe. |

### Learner Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Learner to Course](actions/invite-learner-to-course.md) | create | Invites a learner to a course in EducateMe. |
| [Invite Learner to Many Courses](actions/invite-learner-to-many-courses.md) | create | Invites a learner to multiple courses in EducateMe. |
| [Remove Learner from Course](actions/remove-learner-from-course.md) | delete | Removes a learner from a course in EducateMe. |

### Learner Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Learner Session](actions/create-learner-session.md) | create | Creates a learner session in EducateMe. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Course Schedules](actions/list-course-schedules.md) | read | Lists course schedules in EducateMe. |
| [Schedule Event Activities for Course](actions/schedule-event-activities-for-course.md) | create | Schedules event activities for a course in EducateMe. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Learner Submissions](actions/list-learner-submissions.md) | read | Lists learner submissions for a course in EducateMe. |
| [Submit Assignment for Learner](actions/submit-assignment-for-learner.md) | create | Submits an assignment for a learner in EducateMe. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in EducateMe. |
| [List Tags](actions/list-tags.md) | read | Lists tags in EducateMe. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [List Course Transcripts](actions/list-course-transcripts.md) | read | Lists course transcripts in EducateMe. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Lists users in EducateMe. |
| [Update User](actions/update-user.md) | update | Updates an existing user in EducateMe. |

