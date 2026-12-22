# <img src="https://images.mindcloud.co/apps/icons/hires-ats_1774549058671.png" alt="100Hires ATS logo" width="28" height="28"> 100Hires ATS: Universal API

Manage candidates, applications, jobs, forms, and recruiting workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hiresATS/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://100hires.com
- **Vendor API docs:** https://100hires.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiresATS/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (33)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Advance Application To Next Stage](actions/advance-application-to-next-stage.md) | update | Advances an application to the next stage in 100Hires ATS. |
| [Create Application](actions/create-application.md) | create | Creates a new application in 100Hires ATS. |
| [Get Application](actions/get-application.md) | read | Retrieves an application from 100Hires ATS. |
| [Get Application AI Score](actions/get-application-ai-score.md) | read | Retrieves an application's AI score from 100Hires ATS. |
| [List Applications](actions/list-applications.md) | read | Lists the applications in 100Hires ATS. |
| [Mark Application As Hired](actions/mark-application-as-hired.md) | update | Marks an application as hired in 100Hires ATS. |
| [Move Application To Stage](actions/move-application-to-stage.md) | update | Moves an application to a stage in 100Hires ATS. |
| [Reject Application](actions/reject-application.md) | update | Rejects an application in 100Hires ATS. |
| [Transfer Application To Another Job](actions/transfer-application-to-another-job.md) | update | Transfers an application to another job in 100Hires ATS. |
| [Update Application](actions/update-application.md) | update | Updates an existing application in 100Hires ATS. |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Add Tags To Candidates](actions/batch-add-tags-to-candidates.md) | update | Adds tags to multiple candidates in 100Hires ATS. |
| [Batch Remove Tags From Candidates](actions/batch-remove-tags-from-candidates.md) | update | Removes tags from multiple candidates in 100Hires ATS. |
| [Create Candidate](actions/create-candidate.md) | create | Creates a new candidate in 100Hires ATS. |
| [Get Candidate](actions/get-candidate.md) | read | Retrieves a candidate from 100Hires ATS. |
| [List Candidates](actions/list-candidates.md) | read | Lists the candidates in 100Hires ATS. |
| [Update Candidate](actions/update-candidate.md) | update | Updates an existing candidate in 100Hires ATS. |

### Candidate Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Candidate Activities](actions/list-candidate-activities.md) | read | Lists a candidate's activities in 100Hires ATS. |

### Evaluation Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Application Evaluation Forms](actions/list-application-evaluation-forms.md) | read | Lists filled evaluation forms for an application in 100Hires ATS. |

### Hiring Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Hiring Team Member](actions/add-hiring-team-member.md) | update | Adds a hiring team member to a job in 100Hires ATS. |
| [List Job Hiring Team](actions/list-job-hiring-team.md) | read | Lists a job's hiring team in 100Hires ATS. |

### Interview

| Action | Operation | Description |
| --- | --- | --- |
| [Create Interview](actions/create-interview.md) | create | Schedules an interview for an application in 100Hires ATS. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in 100Hires ATS. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from 100Hires ATS. |
| [List Jobs](actions/list-jobs.md) | read | Lists the jobs in 100Hires ATS. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in 100Hires ATS. |
| [Update Job Status](actions/update-job-status.md) | update | Updates a job's status in 100Hires ATS. |

### Mail Account

| Action | Operation | Description |
| --- | --- | --- |
| [List User Mail Accounts](actions/list-user-mail-accounts.md) | read | Lists a user's mail accounts in 100Hires ATS. |

### Rejection Reason

| Action | Operation | Description |
| --- | --- | --- |
| [List Rejection Reasons](actions/list-rejection-reasons.md) | read | Lists the rejection reasons in 100Hires ATS. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Tags](actions/list-company-tags.md) | read | Lists the company tags in 100Hires ATS. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from 100Hires ATS. |
| [List Users](actions/list-users.md) | read | Lists the users in 100Hires ATS. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read | Lists the workflows in 100Hires ATS. |

### Workflow Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Stages](actions/list-workflow-stages.md) | read | Lists the workflow stages in 100Hires ATS. |

