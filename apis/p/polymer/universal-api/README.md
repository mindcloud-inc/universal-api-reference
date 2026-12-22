# <img src="https://images.mindcloud.co/apps/icons/favicon-developer-polymer-co-48x48_1778268859979.png" alt="Polymer logo" width="28" height="28"> Polymer: Universal API

Polymer is an applicant tracking system API for managing organizations, hiring users, jobs, candidates, job applications, comments, reviews, hiring stages, and application messages.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/polymer/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://polymer.co
- **Vendor API docs:** https://developer.polymer.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Candidate](actions/get-candidate.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/polymer/actions/get-candidate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Active Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Users](actions/list-active-users.md) | read | Retrieves active organization users from Polymer. |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Candidate](actions/get-candidate.md) | read | Retrieves a candidate from Polymer. |

### Candidate With Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Candidate With Applications](actions/get-candidate-with-applications.md) | read | Retrieves a candidate and job applications from Polymer. |

### Candidates

| Action | Operation | Description |
| --- | --- | --- |
| [List Candidates](actions/list-candidates.md) | read | Retrieves candidates from Polymer. |

### Deactivated Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Deactivated Users](actions/list-deactivated-users.md) | read | Retrieves deactivated organization users from Polymer. |

### Hiring Stage Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hiring Stage Events](actions/get-hiring-stage-events.md) | read | Retrieves hiring stage events for a job application in Polymer. |

### Hiring Stages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hiring Stages](actions/get-hiring-stages.md) | read | Retrieves hiring stages for a job in Polymer. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Polymer. |

### Job Application

| Action | Operation | Description |
| --- | --- | --- |
| [Apply For Job](actions/apply-for-job.md) | create | Applies a candidate to a job in Polymer. |
| [Get Job Application](actions/get-job-application.md) | read | Retrieves a job application from Polymer. |
| [Import Job Application](actions/import-job-application.md) | create | Imports a job application into Polymer. |

### Job Application Archive

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Job Application](actions/archive-job-application.md) | update | Archives a job application in Polymer. |

### Job Application Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Application Comment](actions/create-job-application-comment.md) | create | Creates a comment for a job application in Polymer. |
| [Delete Job Application Comment](actions/delete-job-application-comment.md) | delete | Deletes an existing job application comment from Polymer. |
| [Update Job Application Comment](actions/update-job-application-comment.md) | update | Updates an existing job application comment in Polymer. |

### Job Application Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Application Comments](actions/get-job-application-comments.md) | read | Retrieves comments for a job application in Polymer. |

### Job Application Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Application Messages](actions/get-job-application-messages.md) | read | Retrieves messages for a job application in Polymer. |

### Job Application Review

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Application Review](actions/create-job-application-review.md) | create | Creates a review for a job application in Polymer. |
| [Delete Job Application Review](actions/delete-job-application-review.md) | delete | Deletes an existing job application review from Polymer. |
| [Update Job Application Review](actions/update-job-application-review.md) | update | Updates an existing job application review in Polymer. |

### Job Application Reviews

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Application Reviews](actions/get-job-application-reviews.md) | read | Retrieves reviews for a job application in Polymer. |

### Job Application Stage

| Action | Operation | Description |
| --- | --- | --- |
| [Move Job Application Stage](actions/move-job-application-stage.md) | update | Moves a job application to a hiring stage in Polymer. |

### Job Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Applications](actions/list-job-applications.md) | read | Retrieves job applications from Polymer. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from Polymer. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves the current organization from Polymer. |

### Organization User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization User](actions/get-organization-user.md) | read | Retrieves an organization user from Polymer. |

### Resume Export Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resume Export](actions/get-resume-export.md) | read | Retrieves a resume export job from Polymer. |
| [Start Resume Export](actions/start-resume-export.md) | create | Starts a resume export job in Polymer. |

