# <img src="https://images.mindcloud.co/apps/icons/cropped-favicon-5-32x32_1777051620793.png" alt="TalentLyft logo" width="28" height="28"> TalentLyft: Universal API

TalentLyft is recruiting software for sourcing candidates, managing jobs, forms, applications, and team members.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/talentLyft/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.talentlyft.com/
- **Vendor API docs:** https://developers.talentlyft.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Members](actions/list-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentLyft/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Department](actions/create-department.md) | create | Creates a new department in TalentLyft. |
| [Delete Department](actions/delete-department.md) | delete | Deletes an existing department from TalentLyft. |
| [Get Department](actions/get-department.md) | read | Retrieves a department from TalentLyft. |
| [Get Department By External ID](actions/get-department-by-external-id.md) | read | Retrieves a department in TalentLyft by external ID. |
| [Get Departments](actions/get-departments.md) | read | Retrieves all departments from TalentLyft. |
| [Update Department](actions/update-department.md) | update | Updates an existing department in TalentLyft. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employees](actions/get-employees.md) | read | Retrieves all employees from TalentLyft. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forms](actions/get-forms.md) | read | Retrieves all forms from TalentLyft. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Jobs](actions/get-jobs.md) | read | Retrieves all jobs from TalentLyft. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Articles](actions/get-articles.md) | read | Retrieves all articles from TalentLyft. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Locations](actions/get-job-locations.md) | read | Retrieves public job locations from TalentLyft. |

### Meetings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meetings](actions/get-meetings.md) | read | Retrieves all meetings from TalentLyft. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves all company members from TalentLyft. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves a pipeline from TalentLyft. |
| [Get Pipelines](actions/get-pipelines.md) | read | Retrieves all pipelines from TalentLyft. |

### Rejection Reasons

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rejection Reason](actions/create-rejection-reason.md) | create | Creates a new rejection reason in TalentLyft. |
| [Delete Rejection Reason](actions/delete-rejection-reason.md) | delete | Deletes an existing rejection reason from TalentLyft. |
| [Get Rejection Reason](actions/get-rejection-reason.md) | read | Retrieves a rejection reason from TalentLyft. |
| [Get Rejection Reasons](actions/get-rejection-reasons.md) | read | Retrieves rejection reasons from TalentLyft. |
| [Update Rejection Reason](actions/update-rejection-reason.md) | update | Updates an existing rejection reason in TalentLyft. |

