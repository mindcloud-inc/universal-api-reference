# <img src="https://images.mindcloud.co/apps/icons/typeform_1772117881079.png" alt="Typeform logo" width="28" height="28"> Typeform: Universal API

Build forms, collect responses, personalize flows, and analyze results.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/typeform/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 48
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.typeform.com
- **Vendor API docs:** https://www.typeform.com/developers/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Details](actions/get-current-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeform/actions/get-current-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (48)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download All Files Uploaded by Respondents for a Form](actions/download-all-files-uploaded-by-respondents-for-a-form.md) | read |  |
| [Get a File from a Response](actions/get-a-file-from-a-response.md) | read |  |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read |  |
| [List Forms](actions/list-forms.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Auto-Translate Form](actions/auto-translate-form.md) | create |  |
| [Create Account Workspace](actions/create-account-workspace.md) | create |  |
| [Create Form](actions/create-form.md) | create |  |
| [Create Image](actions/create-image.md) | create |  |
| [Create or Update Webhook](actions/create-or-update-webhook.md) | update |  |
| [Create Theme](actions/create-theme.md) | create |  |
| [Create Workspace](actions/create-workspace.md) | create |  |
| [Delete Form](actions/delete-form.md) | delete |  |
| [Delete Form Translation](actions/delete-form-translation.md) | delete |  |
| [Delete Image](actions/delete-image.md) | delete |  |
| [Delete Responses](actions/delete-responses.md) | delete |  |
| [Delete Theme](actions/delete-theme.md) | delete |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Delete Workspace](actions/delete-workspace.md) | delete |  |
| [Get Audio Master File (Download)](actions/get-audio-master-file-download.md) | read |  |
| [Get Video Master File (Download)](actions/get-video-master-file-download.md) | read |  |
| [List Account Workspaces](actions/list-account-workspaces.md) | read |  |
| [List Images](actions/list-images.md) | read |  |
| [List Themes](actions/list-themes.md) | read |  |
| [List Translation Statuses](actions/list-translation-statuses.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Request Audio Master File Generation](actions/request-audio-master-file-generation.md) | create |  |
| [Request Video Master File Generation](actions/request-video-master-file-generation.md) | create |  |
| [Retrieve Background by Size](actions/retrieve-background-by-size.md) | read |  |
| [Retrieve Choice Image by Size](actions/retrieve-choice-image-by-size.md) | read |  |
| [Retrieve Custom Form Messages](actions/retrieve-custom-form-messages.md) | read |  |
| [Retrieve Form Translation](actions/retrieve-form-translation.md) | read |  |
| [Retrieve Image](actions/retrieve-image.md) | read |  |
| [Retrieve Image by Size](actions/retrieve-image-by-size.md) | read |  |
| [Retrieve Single Webhook](actions/retrieve-single-webhook.md) | read |  |
| [Retrieve Theme](actions/retrieve-theme.md) | read |  |
| [Retrieve Translation Payload](actions/retrieve-translation-payload.md) | read |  |
| [Retrieve Workspace](actions/retrieve-workspace.md) | read |  |
| [Update Custom Messages](actions/update-custom-messages.md) | update |  |
| [Update Form](actions/update-form.md) | update |  |
| [Update Form (Patch)](actions/update-form-patch.md) | update |  |
| [Update Form Translation](actions/update-form-translation.md) | update |  |
| [Update Theme (Partial Update)](actions/update-theme-partial-update.md) | update |  |
| [Update Theme (Whole Definition)](actions/update-theme-whole-definition.md) | update |  |
| [Update Workspace](actions/update-workspace.md) | update |  |
| [Upload a Video File](actions/upload-a-video-file.md) | create |  |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Responses](actions/list-responses.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Details](actions/get-current-user-details.md) | read |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read |  |

