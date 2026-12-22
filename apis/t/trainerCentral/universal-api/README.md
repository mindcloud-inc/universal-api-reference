# <img src="https://images.mindcloud.co/apps/icons/trainer-central_1774363120429.png" alt="TrainerCentral logo" width="28" height="28"> TrainerCentral: Universal API

Create courses, host workshops, and manage learners with TrainerCentral

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trainerCentral/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.trainercentral.com
- **Vendor API docs:** https://help.trainercentral.com/portal/en/kb/trainercentral/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Courses](actions/list-courses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/list-courses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (12)

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Create Course](actions/create-course.md) | create | Creates a new course in TrainerCentral. |
| [List Courses](actions/list-courses.md) | read | Retrieves courses from TrainerCentral. |

### Courseattendee

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Learner to Course](actions/invite-learner-to-course.md) | create | Invites a learner to a course in TrainerCentral. |

### Coursemember

| Action | Operation | Description |
| --- | --- | --- |
| [List Course Members](actions/list-course-members.md) | read | Retrieves course members from TrainerCentral. |

### Learner

| Action | Operation | Description |
| --- | --- | --- |
| [List Academy Learners](actions/list-academy-learners.md) | read | Retrieves academy learners from TrainerCentral. |

### Learnerinfo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Learner Info](actions/get-learner-info.md) | read | Retrieves learner info from signup forms in TrainerCentral. |

### Portal

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Portals](actions/list-organization-portals.md) | read | Retrieves organization portals from TrainerCentral. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chapter](actions/create-chapter.md) | create | Creates a new chapter in TrainerCentral. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lesson](actions/create-lesson.md) | create | Creates a lesson in TrainerCentral. |
| [Create Live Lesson](actions/create-live-lesson.md) | create | Creates a live lesson in TrainerCentral. |
| [Create Live Workshop](actions/create-live-workshop.md) | create | Creates a live workshop in TrainerCentral. |
| [List Upcoming Sessions](actions/list-upcoming-sessions.md) | read | Retrieves upcoming live workshops from TrainerCentral. |

