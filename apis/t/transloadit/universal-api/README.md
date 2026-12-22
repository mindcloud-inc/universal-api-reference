# <img src="https://images.mindcloud.co/apps/icons/transloadit_1774617560885.png" alt="Transloadit logo" width="28" height="28"> Transloadit: Universal API

Transloadit is a file and media processing platform for uploads, transformations, encoding, and delivery through its API-driven Assembly workflow.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/transloadit/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://transloadit.com
- **Vendor API docs:** https://transloadit.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assemblies](actions/list-assemblies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/list-assemblies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Assembly

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Assembly](actions/cancel-assembly.md) | delete | Cancels a running assembly in Transloadit. |
| [Create Assembly](actions/create-assembly.md) | create | Creates a new assembly in Transloadit. |
| [List Assemblies](actions/list-assemblies.md) | read | Retrieves a list of assemblies from Transloadit. |
| [Replay Assembly](actions/replay-assembly.md) | create | Replays an existing assembly in Transloadit. |
| [Retrieve Assembly Status](actions/retrieve-assembly-status.md) | read | Retrieves an assembly status from Transloadit. |

### Assembly Notification Replay

| Action | Operation | Description |
| --- | --- | --- |
| [Replay Assembly Notification](actions/replay-assembly-notification.md) | create | Replays an assembly notification in Transloadit. |

### Monthly Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve a month's bill](actions/retrieve-months-bill.md) | read | Retrieves a monthly bill from Transloadit. |

### Queue Job Slots

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve currently used priority job slots](actions/retrieve-priority-job-slots.md) | read | Retrieves currently used priority job slots from Transloadit. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Transloadit. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Transloadit. |
| [Edit Template](actions/edit-template.md) | update | Updates an existing template in Transloadit. |
| [List Templates](actions/list-templates.md) | read | Retrieves a list of templates from Transloadit. |
| [Retrieve Template](actions/retrieve-template.md) | read | Retrieves a template by ID from Transloadit. |

### Template Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Credential](actions/create-template-credential.md) | create | Creates a new template credential in Transloadit. |
| [Delete Template Credential](actions/delete-template-credential.md) | delete | Deletes an existing template credential from Transloadit. |
| [Edit Template Credential](actions/edit-template-credential.md) | update | Updates an existing template credential in Transloadit. |
| [List Template Credentials](actions/list-template-credentials.md) | read | Retrieves a list of template credentials from Transloadit. |
| [Retrieve Template Credential](actions/retrieve-template-credential.md) | read | Retrieves a template credential from Transloadit. |

