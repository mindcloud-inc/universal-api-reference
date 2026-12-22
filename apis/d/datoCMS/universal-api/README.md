# <img src="https://images.mindcloud.co/apps/icons/o0t6ov61lwhl8g3bc5nnle9r1ugz_1771709580523.png" alt="DatoCMS logo" width="28" height="28"> DatoCMS: Universal API

Manage content models, publish assets, localize content, and ship updates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/datoCMS/latest
- **Category:** Website & App Building / CMS
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.datocms.com/
- **Vendor API docs:** https://www.datocms.com/docs/content-management-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Site](actions/get-site.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/get-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Deploy Events](actions/list-deploy-events.md) | read | Retrieves deploy events from DatoCMS. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in DatoCMS. |
| [Create Fieldset](actions/create-fieldset.md) | create | Creates a new fieldset in DatoCMS. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from DatoCMS. |
| [Delete Fieldset](actions/delete-fieldset.md) | delete | Deletes an existing fieldset from DatoCMS. |
| [Duplicate Field](actions/duplicate-field.md) | create | Creates a duplicate field in DatoCMS. |
| [Get Field](actions/get-field.md) | read | Retrieves a field from DatoCMS. |
| [Get Fieldset](actions/get-fieldset.md) | read | Retrieves a fieldset from DatoCMS. |
| [List Model Fields](actions/list-model-fields.md) | read | Retrieves fields for a model in DatoCMS. |
| [List Model Fieldsets](actions/list-model-fieldsets.md) | read | Retrieves fieldsets for a model in DatoCMS. |
| [Update Field](actions/update-field.md) | update | Updates an existing field in DatoCMS. |
| [Update Fieldset](actions/update-fieldset.md) | update | Updates an existing fieldset in DatoCMS. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create Upload](actions/create-upload.md) | create | Creates a new upload in DatoCMS. |
| [Delete Upload](actions/delete-upload.md) | delete | Deletes an existing upload from DatoCMS. |
| [Get Upload](actions/get-upload.md) | read | Retrieves an upload from DatoCMS. |
| [List Referenced Records for Upload](actions/list-referenced-records-for-upload.md) | read | Retrieves records referencing an upload in DatoCMS. |
| [List Uploads](actions/list-uploads.md) | read | Retrieves uploads from DatoCMS. |
| [Update Upload](actions/update-upload.md) | update | Updates an existing upload in DatoCMS. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [List Invitations](actions/list-invitations.md) | read | Retrieves invitations from DatoCMS. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Record](actions/create-draft-record.md) | create | Creates a new draft record in DatoCMS. |
| [Create Scheduled Publication](actions/create-scheduled-publication.md) | create | Creates a scheduled publication in DatoCMS. |
| [Create Scheduled Unpublishing](actions/create-scheduled-unpublishing.md) | create | Creates a scheduled unpublishing in DatoCMS. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from DatoCMS. |
| [Delete Scheduled Publication](actions/delete-scheduled-publication.md) | delete | Deletes a scheduled publication from DatoCMS. |
| [Delete Scheduled Unpublishing](actions/delete-scheduled-unpublishing.md) | delete | Deletes a scheduled unpublishing from DatoCMS. |
| [Duplicate Record](actions/duplicate-record.md) | create | Creates a duplicate record in DatoCMS. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from DatoCMS. |
| [Get Record Current vs Published State](actions/get-record-current-vs-published-state.md) | read | Retrieves current and published record states from DatoCMS. |
| [Get Record Version](actions/get-record-version.md) | read | Retrieves a record version from DatoCMS. |
| [List Items](actions/list-items.md) | read | Retrieves records from DatoCMS. |
| [List Record Versions](actions/list-record-versions.md) | read | Retrieves record versions from DatoCMS. |
| [List Referenced Records for Record](actions/list-referenced-records-for-record.md) | read | Retrieves records referenced by a record in DatoCMS. |
| [Publish Record](actions/publish-record.md) | update | Publishes a record in DatoCMS. |
| [Restore Record Version](actions/restore-record-version.md) | update | Restores a record version in DatoCMS. |
| [Unpublish Record](actions/unpublish-record.md) | update | Unpublishes a record in DatoCMS. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in DatoCMS. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model](actions/create-model.md) | create | Creates a new model in DatoCMS. |
| [Delete Model](actions/delete-model.md) | delete | Deletes an existing model from DatoCMS. |
| [Duplicate Model](actions/duplicate-model.md) | create | Creates a duplicate model in DatoCMS. |
| [Get Model](actions/get-model.md) | read | Retrieves a model from DatoCMS. |
| [List Models](actions/list-models.md) | read | Retrieves models from DatoCMS. |
| [Update Model](actions/update-model.md) | update | Updates an existing model in DatoCMS. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site](actions/get-site.md) | read | Retrieves site settings from DatoCMS. |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from DatoCMS. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from DatoCMS. |
| [Update Site Settings](actions/update-site-settings.md) | update | Updates site settings in DatoCMS. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Result](actions/get-job-result.md) | read | Retrieves a job result from DatoCMS. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from DatoCMS. |

### Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [List Build Triggers](actions/list-build-triggers.md) | read | Retrieves build triggers from DatoCMS. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Collaborators](actions/list-collaborators.md) | read | Retrieves collaborators from DatoCMS. |

