# <img src="https://images.mindcloud.co/apps/icons/avionte_1777387293287.png" alt="Avionte logo" width="28" height="28"> Avionte: Universal API

The only true end-to-end staffing and recruiting software in one single platform

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/avionte/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.avionte.com
- **Vendor API docs:** https://developer.avionte.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Branches](actions/get-branches.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avionte/actions/get-branches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Branches

| Action | Operation | Description |
| --- | --- | --- |
| [Get Branches](actions/get-branches.md) | read | Retrieves branches from Avionte. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Company](actions/get-a-company.md) | read | Retrieves a company from Avionte. |
| [Get Company IDs](actions/get-company-ids.md) | read | Retrieves company IDs from Avionte. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Job](actions/get-a-job.md) | read | Retrieves a job from Avionte. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Talent to Pipeline Stage](actions/add-talent-to-pipeline-stage.md) | create |  |
| [Create Talent Activity](actions/create-talent-activity.md) | create |  |
| [Create Talent Tag](actions/create-talent-tag.md) | create |  |
| [Get a Contact](actions/get-a-contact.md) | read | Retrieves a contact from Avionte. |
| [Get a Department](actions/get-a-department.md) | read | Retrieves a department from Avionte. |
| [Get a List of Talent Assessments](actions/get-a-list-of-talent-assessments.md) | read | Retrieves talent assessments from Avionte. |
| [Get a Placement](actions/get-a-placement.md) | read | Retrieves a placement from Avionte. |
| [Get a Talent Nomination Stage](actions/get-a-talent-nomination-stage.md) | read |  |
| [Get Applicant Posted Jobs](actions/get-applicant-posted-jobs.md) | read | Retrieves posted jobs for a talent from Avionte. |
| [Get Available Talent Statuses](actions/get-available-talent-statuses.md) | read | Retrieves talent statuses from Avionte. |
| [Get Certificates](actions/get-certificates.md) | read | Retrieves certificates from Avionte. |
| [Get Contact IDs](actions/get-contact-ids.md) | read | Retrieves contact IDs from Avionte. |
| [Get Department IDs](actions/get-department-ids.md) | read | Retrieves department IDs from Avionte. |
| [Get Job IDs](actions/get-job-ids.md) | read |  |
| [Get Placement IDs](actions/get-placement-ids.md) | read | Retrieves placement IDs from Avionte. |
| [Get Skill Positions](actions/get-skill-positions.md) | read | Retrieves skill positions from Avionte. |
| [Get Talent Document Types](actions/get-talent-document-types.md) | read | Retrieves talent document types from Avionte. |
| [Get Talent Documents](actions/get-talent-documents.md) | read |  |
| [Get Talent IDs](actions/get-talent-ids.md) | create |  |
| [Get Talent Onboarding Tasks](actions/get-talent-onboarding-tasks.md) | read | Retrieves talent onboarding tasks from Avionte. |
| [Get Talent Referrals](actions/get-talent-referrals.md) | read | Retrieves talent referrals from Avionte. |
| [Get Talent Skills](actions/get-talent-skills.md) | read | Retrieves talent skills from Avionte. |
| [Get Talent Tags](actions/get-talent-tags.md) | read |  |
| [Get Web Applicants for a Job](actions/get-web-applicants-for-a-job.md) | read |  |
| [Get Web Applications for a Talent](actions/get-web-applications-for-a-talent.md) | read |  |
| [Query Multiple Jobs](actions/query-multiple-jobs.md) | create |  |
| [Query Multiple Talents](actions/query-multiple-talents.md) | create |  |
| [Query Multiple Web Applicants](actions/query-multiple-web-applicants.md) | create |  |
| [Update Talent](actions/update-talent.md) | update |  |

