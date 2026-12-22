# <img src="https://images.mindcloud.co/apps/icons/image-2839-vectorized_1777470940815.png" alt="AbcSubmit logo" width="28" height="28"> AbcSubmit: Universal API

Create forms, collect submissions, and automate workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/abcSubmit/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.abcsubmit.com/
- **Vendor API docs:** https://www.abcsubmit.com/site/api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Plan](actions/get-my-plan.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abcSubmit/actions/get-my-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Authentication Response

| Action | Operation | Description |
| --- | --- | --- |
| [Login](actions/login.md) | read | Authenticates a user in AbcSubmit. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Document](actions/get-form-document.md) | read | Retrieves a form document from AbcSubmit. |
| [Get Form JS Embed Code](actions/get-form-js-embed-code.md) | read | Retrieves JavaScript embed code for an AbcSubmit form. |
| [List Forms](actions/list-forms.md) | read | Retrieves your forms from AbcSubmit. |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Export Submissions](actions/export-submissions.md) | read | Creates a submission export request for an AbcSubmit form. |
| [Get Submissions](actions/get-submissions.md) | read | Retrieves submissions for an AbcSubmit form. |
| [Get Submissions Count](actions/get-submissions-count.md) | read | Retrieves the submission count for an AbcSubmit form. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Plan](actions/get-my-plan.md) | read | Retrieves your current AbcSubmit plan limits. |

### Subscription Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Upgrade Plans](actions/get-my-upgrade-plans.md) | read | Retrieves your personalized upgrade plans from AbcSubmit. |
| [List Plans](actions/list-plans.md) | read | Retrieves public subscription plans from AbcSubmit. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Template Document](actions/get-form-template-document.md) | read | Retrieves a form template document from AbcSubmit. |
| [List Form Templates](actions/list-form-templates.md) | read | Retrieves form templates from AbcSubmit. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Change Password](actions/change-password.md) | update | Updates a user's password in AbcSubmit. |
| [Create Account](actions/create-account.md) | create | Creates a new AbcSubmit account. |
| [Forgot Password](actions/forgot-password.md) | update | Requests an AbcSubmit password reset email. |
| [Get My Stats](actions/get-my-stats.md) | read | Retrieves your current AbcSubmit plan usage. |

