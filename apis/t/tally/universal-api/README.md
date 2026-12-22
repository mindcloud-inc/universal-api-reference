# <img src="https://images.mindcloud.co/apps/icons/tally-square-background-removed-1_1763397891885.png" alt="Tally logo" width="28" height="28"> Tally: Universal API

Build forms, collect payments, capture submissions, and automate follow-ups.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tally/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tally.so/
- **Vendor API docs:** https://developers.tally.so/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tally/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Form](actions/delete-form.md) | delete |  |
| [Get Form](actions/get-form.md) | read |  |
| [List Forms](actions/list-forms.md) | read |  |

### Form Question

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Questions](actions/list-form-questions.md) | read |  |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Form Submission](actions/delete-form-submission.md) | delete |  |
| [Get Form Submission](actions/get-form-submission.md) | read |  |
| [List Form Submissions](actions/list-form-submissions.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Invite](actions/cancel-invite.md) | delete |  |
| [Create Invite](actions/create-invite.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Get User Info](actions/get-user-info.md) | read |  |
| [List Invites](actions/list-invites.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create |  |
| [Delete Workspace](actions/delete-workspace.md) | delete |  |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |
| [Update Workspace](actions/update-workspace.md) | update |  |

