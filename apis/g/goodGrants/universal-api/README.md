# <img src="https://images.mindcloud.co/apps/icons/good-grants_1775662460958.png" alt="Good Grants logo" width="28" height="28"> Good Grants: Universal API

Good Grants is grants management software for running grant, award, and scholarship programs. This app wraps the official Good Grants API for working with forms, applications, users, funds, seasons, and related grant-program resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goodGrants/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://goodgrants.com
- **Vendor API docs:** https://apidocs.goodgrants.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get account](actions/get-account.md) | read | Retrieves account details from Good Grants. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create application](actions/create-application.md) | create | Creates a new application in Good Grants. |
| [Delete application](actions/delete-application.md) | delete | Deletes an existing application from Good Grants. |
| [Get application](actions/get-application.md) | read | Retrieves an application from Good Grants. |
| [List applications](actions/list-applications.md) | read | Retrieves applications from Good Grants. |
| [Update application](actions/update-application.md) | update | Updates an existing application in Good Grants. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List categories](actions/list-categories.md) | read | Retrieves categories from Good Grants. |

### Chapter

| Action | Operation | Description |
| --- | --- | --- |
| [List chapters](actions/list-chapters.md) | read | Retrieves chapters from Good Grants. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create field](actions/create-field.md) | create | Creates a new field in Good Grants. |
| [List fields](actions/list-fields.md) | read | Retrieves fields from Good Grants. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get form](actions/get-form.md) | read | Retrieves a form from Good Grants. |
| [List forms](actions/list-forms.md) | read | Retrieves forms from Good Grants. |

### Grant Status

| Action | Operation | Description |
| --- | --- | --- |
| [List grant statuses](actions/list-grant-statuses.md) | read | Retrieves grant statuses from Good Grants. |

### Season

| Action | Operation | Description |
| --- | --- | --- |
| [List seasons](actions/list-seasons.md) | read | Retrieves seasons from Good Grants. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create user](actions/create-user.md) | create | Creates a new user in Good Grants. |
| [Delete user](actions/delete-user.md) | delete | Deletes an existing user from Good Grants. |
| [Get user](actions/get-user.md) | read | Retrieves a user from Good Grants by slug or email. |
| [List users](actions/list-users.md) | read | Retrieves users from Good Grants. |
| [Update user](actions/update-user.md) | update | Updates an existing user in Good Grants. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create webhook](actions/create-webhook.md) | create | Creates a new webhook in Good Grants. |
| [Delete webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Good Grants. |
| [Get webhook](actions/get-webhook.md) | read | Retrieves a webhook from Good Grants. |
| [List webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Good Grants. |
| [Update webhook](actions/update-webhook.md) | update | Updates an existing webhook in Good Grants. |

