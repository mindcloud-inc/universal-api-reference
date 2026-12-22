# <img src="https://images.mindcloud.co/apps/icons/localazy_1782742333609.png" alt="Localazy logo" width="28" height="28"> Localazy: Universal API

Manage translation projects, files, glossary, screenshots, and AI translations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/localazy/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://localazy.com
- **Vendor API docs:** https://localazy.com/docs/api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/localazy/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Screenshot](actions/create-screenshot.md) | create | Creates a new screenshot in a Localazy project. |
| [Delete Screenshot](actions/delete-screenshot.md) | delete | Deletes an existing screenshot from a Localazy project. |
| [List Screenshots](actions/list-screenshots.md) | read | Retrieves screenshots from a Localazy project. |
| [Replace Screenshot Image](actions/replace-screenshot-image.md) | update | Updates an existing screenshot image in a Localazy project. |
| [Update Screenshot Metadata](actions/update-screenshot-metadata.md) | update | Updates screenshot tags, phrases, or metadata in Localazy. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Source Key](actions/delete-source-key.md) | delete | Deletes an existing source key from Localazy. |
| [Download File](actions/download-file.md) | read | Retrieves a translated file from Localazy. |
| [List File Keys](actions/list-file-keys.md) | read | Retrieves file keys for a project file in Localazy. |
| [List Project Files](actions/list-project-files.md) | read | Retrieves project files from Localazy. |
| [Update Source Key](actions/update-source-key.md) | update | Updates an existing source key in Localazy. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Import Project Content](actions/import-project-content.md) | create | Imports localization files into a Localazy project. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Localazy. |
| [Translate With AI](actions/translate-with-ai.md) | create | Creates AI translations for source strings in Localazy. |

### Releases

| Action | Operation | Description |
| --- | --- | --- |
| [List CDN Metadata](actions/list-cdn-metadata.md) | read | Retrieves CDN metadata from a Localazy project. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Secret](actions/get-webhook-secret.md) | read | Retrieves the webhook secret from a Localazy project. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Screenshot Tags](actions/list-screenshot-tags.md) | read | Retrieves screenshot tags from a Localazy project. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Glossary Term](actions/create-glossary-term.md) | create | Creates a new glossary term in a Localazy project. |
| [Delete Glossary Term](actions/delete-glossary-term.md) | delete | Deletes an existing glossary term from a Localazy project. |
| [Get Glossary Term](actions/get-glossary-term.md) | read | Retrieves a glossary term from a Localazy project. |
| [List Glossary Terms](actions/list-glossary-terms.md) | read | Retrieves glossary terms from a Localazy project. |
| [List Import Formats](actions/list-import-formats.md) | read | Retrieves supported import formats from Localazy. |
| [Update Glossary Term](actions/update-glossary-term.md) | update | Updates an existing glossary term in a Localazy project. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks Configuration](actions/list-webhooks-configuration.md) | read | Retrieves webhook endpoints from a Localazy project. |
| [Update Webhooks Configuration](actions/update-webhooks-configuration.md) | update | Updates webhook endpoints for a Localazy project. |

