# <img src="https://images.mindcloud.co/apps/icons/florm-icon_1775490996510.png" alt="Florm logo" width="28" height="28"> Florm: Universal API

Build, manage, analyze, and export Florm forms, responses, and workspace analytics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/florm/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://florm.io
- **Vendor API docs:** https://api.florm.io/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Demo Token](actions/get-demo-token.md) | read | Retrieves a demo access token from Florm. |
| [Refresh Access Token](actions/refresh-access-token.md) | read | Refreshes an access token in Florm. |

### Design Theme

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Design Themes](actions/list-public-design-themes.md) | read | Retrieves public design themes from Florm. |

### Export Task

| Action | Operation | Description |
| --- | --- | --- |
| [Export Form Analytics](actions/export-form-analytics.md) | create | Creates an export task for Florm form analytics. |
| [Export Form Answers](actions/export-form-answers.md) | create | Creates an export task for Florm form answers. |
| [Export Form Step Answers](actions/export-form-step-answers.md) | create | Creates an export task for Florm form step answers. |
| [Get Export Task](actions/get-export-task.md) | read | Retrieves a specific Florm export task. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form QR Code](actions/get-form-qr-code.md) | read | Retrieves a QR code for a Florm form. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Form](actions/copy-form.md) | create | Creates a copy of a Florm form. |
| [Create Form](actions/create-form.md) | create | Creates a new form in Florm. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from Florm. |
| [Get Form](actions/get-form.md) | read | Retrieves a specific form from Florm. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from your Florm workspace. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in Florm. |

### Form Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Analytics](actions/get-form-analytics.md) | read | Retrieves analytics for a Florm form. |

### Form Analytics Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Analytics Summary](actions/get-form-analytics-summary.md) | read | Retrieves analytics summary for a Florm form. |

### Form Answer List

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Answers](actions/list-form-answers.md) | read | Retrieves answers for a Florm form. |

### Form Step Answer List

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Step Answers](actions/list-form-step-answers.md) | read | Retrieves answers for a Florm form step. |

### Magic Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Magic Link](actions/create-magic-link.md) | create | Creates a login magic link in Florm. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Login With Magic Link](actions/login-with-magic-link.md) | read | Logs into Florm with a magic link. |
| [Logout](actions/logout.md) | delete | Logs out the current Florm session. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Healthcheck](actions/get-healthcheck.md) | read | Retrieves the current Florm healthcheck status. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Team](actions/get-my-team.md) | read | Retrieves your current team from Florm. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves your user profile from Florm. |
| [Update My Profile](actions/update-my-profile.md) | update | Updates your user profile in Florm. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Workspace](actions/get-my-workspace.md) | read | Retrieves your private workspace from Florm. |

### Workspace Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Metrics](actions/get-workspace-metrics.md) | read | Retrieves metrics for a Florm workspace. |

