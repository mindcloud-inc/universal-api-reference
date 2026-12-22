# <img src="https://images.mindcloud.co/apps/icons/images-24_1776776047196.png" alt="Stripo logo" width="28" height="28"> Stripo: Universal API

Stripo is an email template builder API for generating, managing, translating, and exporting responsive email templates and messages from a Stripo project.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stripo/latest
- **Category:** Communication / Email Communications
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stripo.email/
- **Vendor API docs:** https://api.stripo.email/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Token](actions/validate-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripo/actions/validate-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Token](actions/validate-token.md) | read | Validates a Stripo API token. |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Template](actions/delete-template.md) | delete | Deletes a template from Stripo. |
| [Get Raw Template](actions/get-raw-template.md) | read | Retrieves raw HTML and CSS for a template from Stripo. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Stripo. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Stripo. |

### Email Translation Version

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Email Translations JSON](actions/apply-email-translations-json.md) | update | Applies email translations from a JSON file in Stripo. |
| [Create Email Translation Versions](actions/create-email-translation-versions.md) | create | Creates translation versions for an email in Stripo. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Email](actions/delete-email.md) | delete | Deletes an email from Stripo. |
| [Export Email to eSputnik](actions/export-email-to-esputnik.md) | create | Exports an email from Stripo to eSputnik. |
| [Generate Email](actions/generate-email.md) | create | Generates an email in Stripo from external source data. |
| [Get Email](actions/get-email.md) | read | Retrieves an email from Stripo. |
| [Get Raw Email](actions/get-raw-email.md) | read | Retrieves raw HTML and CSS for an email from Stripo. |
| [List Emails](actions/list-emails.md) | read | Retrieves emails from Stripo. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Email Translations JSON](actions/download-email-translations-json.md) | read | Downloads email translations as a JSON file from Stripo. |
| [Download Template Translations JSON](actions/download-template-translations-json.md) | read | Downloads template translations as a JSON file from Stripo. |
| [Export Email as HTML](actions/export-email-as-html.md) | read | Exports an email as an HTML file from Stripo. |
| [Export Template as HTML](actions/export-template-as-html.md) | read | Exports a template as an HTML file from Stripo. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from Stripo by type. |

### Module

| Action | Operation | Description |
| --- | --- | --- |
| [List Modules](actions/list-modules.md) | read | Retrieves saved modules from Stripo. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Limits](actions/get-organization-limits.md) | read | Retrieves organization limits from Stripo. |

### Srt Transformer

| Action | Operation | Description |
| --- | --- | --- |
| [Create SRT Transformer](actions/create-srt-transformer.md) | create | Creates an SRT transformer in Stripo. |
| [Delete SRT Transformer](actions/delete-srt-transformer.md) | delete | Deletes an SRT transformer from Stripo. |
| [Get SRT Transformer](actions/get-srt-transformer.md) | read | Retrieves an SRT transformer configuration from Stripo. |
| [List SRT Transformers](actions/list-srt-transformers.md) | read | Retrieves SRT transformers from Stripo. |

### Template Translation Version

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Template Translations JSON](actions/apply-template-translations-json.md) | update | Applies template translations from a JSON file in Stripo. |
| [Create Template Translation Versions](actions/create-template-translation-versions.md) | create | Creates translation versions for a template in Stripo. |

