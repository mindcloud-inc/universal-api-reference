# <img src="https://images.mindcloud.co/apps/icons/poodll_1775761148813.png" alt="Poodll logo" width="28" height="28"> Poodll: Universal API

Manage Moodle users, enrollments, groups, cohorts, and site info

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/poodll/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://poodll.com
- **Vendor API docs:** https://support.poodll.com/support/solutions/19000105053

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Site Info](actions/get-site-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-site-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Cohortmembership

| Action | Operation | Description |
| --- | --- | --- |
| [Add Cohort Members](actions/add-cohort-members.md) | create | Adds members to a cohort in Poodll. |
| [Remove Cohort Members](actions/remove-cohort-members.md) | delete | Removes members from a cohort in Poodll. |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Get Courses](actions/get-courses.md) | read | Retrieves course records from Poodll. |
| [Get Courses By Field](actions/get-courses-by-field.md) | read | Finds courses in Poodll by a specific field. |

### Customaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Actions](actions/get-custom-actions.md) | read | Retrieves available custom actions from Poodll. |

### Customactionfield

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Action Details](actions/get-custom-action-details.md) | read | Retrieves custom action field details from Poodll. |

### Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Enrol Users](actions/enrol-users.md) | create | Enrols users in a Poodll course. |
| [Get Enrolled Users](actions/get-enrolled-users.md) | read | Retrieves enrolled users from a Poodll course. |
| [Unenrol Users](actions/unenrol-users.md) | delete | Unenrols users from a Poodll course. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course Groups](actions/get-course-groups.md) | read | Retrieves groups from a Poodll course. |

### Groupmembership

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Members](actions/add-group-members.md) | create | Adds members to a group in Poodll. |
| [Remove Group Members](actions/remove-group-members.md) | delete | Removes members from a group in Poodll. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Info](actions/get-site-info.md) | read | Retrieves site information and services from Poodll. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create Users](actions/create-users.md) | create | Creates new user accounts in Poodll. |
| [Delete Users](actions/delete-users.md) | delete | Deletes existing user accounts from Poodll. |
| [Get Users By Field](actions/get-users-by-field.md) | read | Finds users in Poodll by a specific field. |
| [Search Users](actions/search-users.md) | read | Finds users in Poodll by search criteria. |
| [Update Users](actions/update-users.md) | update | Updates existing user accounts in Poodll. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Deregister Webhook](actions/deregister-webhook.md) | delete | Deregisters a webhook for an event in Poodll. |
| [Register Webhook](actions/register-webhook.md) | create | Registers a webhook for an event in Poodll. |

### Webhooksample

| Action | Operation | Description |
| --- | --- | --- |
| [Sample Webhook](actions/sample-webhook.md) | read | Retrieves a sample webhook payload from Poodll. |

