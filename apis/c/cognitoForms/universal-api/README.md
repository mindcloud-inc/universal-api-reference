# <img src="https://images.mindcloud.co/apps/icons/cognito-forms_1772651633711.png" alt="Cognito Forms logo" width="28" height="28"> Cognito Forms: Universal API

Build forms, collect data, automate workflows, and generate documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cognitoForms/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cognitoforms.com
- **Vendor API docs:** https://www.cognitoforms.com/support/475/data-integration/cognito-forms-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read |  |

### Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entry](actions/create-entry.md) | create |  |
| [Create Internal Entry](actions/create-internal-entry.md) | create |  |
| [Create Public Entry](actions/create-public-entry.md) | create |  |
| [Create Reviewer Entry](actions/create-reviewer-entry.md) | create |  |
| [Delete Entry](actions/delete-entry.md) | delete |  |
| [Get Entry](actions/get-entry.md) | read |  |
| [Import Entries Create New](actions/import-entries-create-new.md) | create |  |
| [Import Entries Sync Entries](actions/import-entries-sync-entries.md) | update |  |
| [Import Entries Update Existing](actions/import-entries-update-existing.md) | update |  |
| [List View Entries](actions/list-view-entries.md) | read |  |
| [List View Entries Select Fields](actions/list-view-entries-select-fields.md) | read |  |
| [List View Entries Select Fields With Count](actions/list-view-entries-select-fields-with-count.md) | read |  |
| [List View Entries With Count](actions/list-view-entries-with-count.md) | read |  |
| [Update Entry](actions/update-entry.md) | update |  |
| [Update Entry As Internal](actions/update-entry-as-internal.md) | update |  |
| [Update Entry As Reviewer](actions/update-entry-as-reviewer.md) | update |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read |  |
| [Upload File](actions/upload-file.md) | create |  |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Input Schema](actions/get-form-input-schema.md) | read |  |
| [Get Form Input Schema With Links](actions/get-form-input-schema-with-links.md) | read |  |
| [Get Form Schema](actions/get-form-schema.md) | read |  |
| [Get Form Schema With Links](actions/get-form-schema-with-links.md) | read |  |
| [List Forms](actions/list-forms.md) | read |  |
| [Set Public Link Availability](actions/set-public-link-availability.md) | update |  |
| [Set Public Link Availability Window](actions/set-public-link-availability-window.md) | update |  |
| [Set Public Link End Availability](actions/set-public-link-end-availability.md) | update |  |
| [Set Public Link Start Availability](actions/set-public-link-start-availability.md) | update |  |
| [Set Public Link Unavailable Message](actions/set-public-link-unavailable-message.md) | update |  |

### Import Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Import Status](actions/get-import-status.md) | read |  |

