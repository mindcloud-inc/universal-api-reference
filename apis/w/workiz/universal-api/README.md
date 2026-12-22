# <img src="https://images.mindcloud.co/apps/icons/workiz_1773347526316.png" alt="Workiz logo" width="28" height="28"> Workiz: Universal API

Schedule jobs, dispatch teams, invoice customers, and manage leads

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/workiz/latest
- **Category:** Support / Field Service
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.workiz.com/
- **Vendor API docs:** https://developer.workiz.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Team Members](actions/list-team-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workiz/actions/list-team-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Add Job Payment](actions/add-job-payment.md) | update | Adds a payment to a job in Workiz. |
| [Assign User to Job](actions/assign-user-to-job.md) | update | Assigns a user to a job in Workiz. |
| [Create Job](actions/create-job.md) | create | Creates a new job in Workiz. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Workiz by UUID. |
| [List Jobs](actions/list-jobs.md) | read | Finds jobs in Workiz by filter criteria. |
| [Unassign User from Job](actions/unassign-user-from-job.md) | update | Unassigns a user from a job in Workiz. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in Workiz. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Lead](actions/activate-lead.md) | update | Activates an existing lead in Workiz. |
| [Assign User to Lead](actions/assign-user-to-lead.md) | update | Assigns a user to a lead in Workiz. |
| [Convert Lead To Job](actions/convert-lead-to-job.md) | update | Converts a lead to a job in Workiz. |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Workiz. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Workiz by UUID. |
| [List Leads](actions/list-leads.md) | read | Finds leads in Workiz by filter criteria. |
| [Mark Lead Lost](actions/mark-lead-lost.md) | update | Marks an existing lead as lost in Workiz. |
| [Unassign User from Lead](actions/unassign-user-from-lead.md) | update | Unassigns a user from a lead in Workiz. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Workiz. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Member](actions/get-team-member.md) | read | Retrieves a team member from Workiz by user ID. |
| [List Team Members](actions/list-team-members.md) | read | Finds all team members in Workiz. |

### Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Offs](actions/list-time-offs.md) | read | Finds time off entries in Workiz. |
| [List Time Offs by User](actions/list-time-offs-by-user.md) | read | Finds time off entries in Workiz by user name. |

