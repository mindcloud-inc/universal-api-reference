# <img src="https://images.mindcloud.co/apps/icons/common-ninja_1774904619607.png" alt="Common Ninja logo" width="28" height="28"> Common Ninja: Universal API

Common Ninja is a website-widget platform with APIs for managing widgets, projects, contacts, submissions, and widget analytics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/commonNinja/latest
- **Category:** Website & App Building / CMS
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.commoninja.com
- **Vendor API docs:** https://developers.commoninja.com/docs/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Details](actions/get-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a project contact from Common Ninja. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves project contacts from Common Ninja. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submission](actions/get-submission.md) | read | Retrieves a project submission from Common Ninja. |
| [List Submissions](actions/list-submissions.md) | read | Retrieves project submissions from Common Ninja. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Common Ninja. |
| [List Projects](actions/list-projects.md) | read | Retrieves user projects from Common Ninja. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves user details from Common Ninja. |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [Create Widget](actions/create-widget.md) | create | Creates a widget in Common Ninja. |
| [Delete Widget](actions/delete-widget.md) | delete | Deletes a widget from Common Ninja. |
| [Get Widget](actions/get-widget.md) | read | Retrieves a widget from Common Ninja. |
| [Get Widget Editor URL](actions/get-widget-editor-url.md) | read | Retrieves a widget editor URL from Common Ninja. |
| [Get Widget Embed Code](actions/get-widget-embed-code.md) | read | Retrieves a widget embed code from Common Ninja. |
| [List Widgets](actions/list-widgets.md) | read | Retrieves user widgets from Common Ninja. |
| [Update Widget](actions/update-widget.md) | update | Updates a widget in Common Ninja. |

### Widget Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget Analytics](actions/get-widget-analytics.md) | read | Retrieves widget analytics from Common Ninja. |

### Widget Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget Type](actions/get-widget-type.md) | read | Retrieves a widget type from Common Ninja. |
| [List Widget Types](actions/list-widget-types.md) | read | Retrieves widget types from Common Ninja. |

### Widget Type Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget Type Schema](actions/get-widget-type-schema.md) | read | Retrieves a widget type schema from Common Ninja. |

