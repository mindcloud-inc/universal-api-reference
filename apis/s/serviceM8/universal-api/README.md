# <img src="https://images.mindcloud.co/apps/icons/service-m8_1773170948302.png" alt="ServiceM8 logo" width="28" height="28"> ServiceM8: Universal API

Manage field service jobs, clients, staff, and job templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/serviceM8/latest
- **Category:** Support / Field Service
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.servicem8.com/
- **Vendor API docs:** https://developer.servicem8.com/docs/rest-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [Get Client](actions/get-client.md) | read |  |
| [List Clients](actions/list-clients.md) | read |  |
| [Update Client](actions/update-client.md) | update |  |

### Company Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company Contact](actions/create-company-contact.md) | create |  |
| [List Company Contacts](actions/list-company-contacts.md) | read |  |
| [Update Company Contact](actions/update-company-contact.md) | update |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |
| [Update Job](actions/update-job.md) | update |  |

### Job Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Activity](actions/create-job-activity.md) | create |  |
| [List Job Activities](actions/list-job-activities.md) | read |  |
| [Update Job Activity](actions/update-job-activity.md) | update |  |

### Job Allocation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Allocation](actions/create-job-allocation.md) | create |  |
| [List Job Allocations](actions/list-job-allocations.md) | read |  |

### Staff Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Staff Member](actions/get-staff-member.md) | read |  |
| [List Staff Members](actions/list-staff-members.md) | read |  |
| [Update Staff Member](actions/update-staff-member.md) | update |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

