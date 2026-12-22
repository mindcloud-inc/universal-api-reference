# <img src="https://images.mindcloud.co/apps/icons/porsline_1774885936800.png" alt="Porsline logo" width="28" height="28"> Porsline: Universal API

Create surveys and forms, collect responses, and analyze results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/porsline/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://porsline.com/en
- **Vendor API docs:** https://developers.porsline.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Folders](actions/list-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/porsline/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Authentication Code

| Action | Operation | Description |
| --- | --- | --- |
| [Create Authentication Codes](actions/create-authentication-codes.md) | create |  |
| [Delete Authentication Codes](actions/delete-authentication-codes.md) | delete |  |
| [List Survey Authentication Codes](actions/list-survey-authentication-codes.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder.md) | delete |  |
| [Get Folder](actions/get-folder.md) | read |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Replace Folder](actions/replace-folder.md) | update |  |
| [Update Folder](actions/update-folder.md) | update |  |

### Hidden Field Hash

| Action | Operation | Description |
| --- | --- | --- |
| [Hash Hidden Fields](actions/hash-hidden-fields.md) | create |  |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notification](actions/create-notification.md) | create |  |
| [Get Notification](actions/get-notification.md) | read |  |
| [List Notifications](actions/list-notifications.md) | read |  |
| [Update Notification](actions/update-notification.md) | update |  |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Create Question](actions/create-question.md) | create |  |
| [Delete Question](actions/delete-question.md) | delete |  |
| [Get Question](actions/get-question.md) | read |  |
| [Update Question](actions/update-question.md) | update |  |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Survey](actions/delete-survey.md) | delete |  |
| [Retrieve Survey](actions/retrieve-survey.md) | read |  |

### Survey Response Export

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Responses Export](actions/get-survey-responses-export.md) | read |  |

### Survey Response Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Responses Results Table](actions/get-survey-responses-results-table.md) | read |  |

### Survey Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Settings](actions/get-survey-settings.md) | read |  |
| [Update Survey Settings](actions/update-survey-settings.md) | update |  |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Variables](actions/create-variables.md) | create |  |
| [List Survey Variables](actions/list-survey-variables.md) | read |  |

