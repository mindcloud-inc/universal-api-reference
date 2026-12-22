# <img src="https://images.mindcloud.co/apps/icons/neeto-form_1774292022019.png" alt="NeetoForm logo" width="28" height="28"> NeetoForm: Universal API

List forms, review submissions, and manage workspace team members

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/neetoForm/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://neetoform.com
- **Vendor API docs:** https://apidocs.neetoform.com/getting-started/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neetoForm/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from a NeetoForm workspace. |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Submissions](actions/list-submissions.md) | read | Retrieves submissions for a NeetoForm form. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Add Team Members](actions/add-team-members.md) | create | Adds team members to a NeetoForm workspace. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from a NeetoForm workspace. |
| [Remove Team Members](actions/remove-team-members.md) | delete |  |
| [Update Team Member](actions/update-team-member.md) | update | Updates an existing team member in NeetoForm. |

