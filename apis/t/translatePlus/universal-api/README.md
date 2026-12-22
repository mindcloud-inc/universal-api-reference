# <img src="https://images.mindcloud.co/apps/icons/translate-plus_1774972220988.png" alt="TranslatePlus logo" width="28" height="28"> TranslatePlus: Universal API

Translate text, localize files, and monitor translation jobs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/translatePlus/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://translateplus.io
- **Vendor API docs:** https://docs.translateplus.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Summary](actions/get-account-summary.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/translatePlus/actions/get-account-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Batch Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Translate Text](actions/batch-translate-text.md) | create | Translates multiple texts in one TranslatePlus request. |

### Email Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Email](actions/translate-email.md) | create | Translates email subject and HTML body in TranslatePlus. |

### Html Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate HTML](actions/translate-html.md) | create | Translates HTML content in TranslatePlus while preserving structure. |

### I18n Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create I18n Translation Job](actions/create-i18n-translation-job.md) | create | Creates a new i18n translation job in TranslatePlus. |
| [Delete I18n Job](actions/delete-i18n-job.md) | delete | Deletes an existing i18n translation job from TranslatePlus. |
| [Get I18n Job Status](actions/get-i18n-job-status.md) | read | Retrieves i18n translation job status from TranslatePlus. |
| [List I18n Jobs](actions/list-i18n-jobs.md) | read | Retrieves i18n translation jobs from TranslatePlus. |

### Language Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Language](actions/detect-language.md) | create | Detects the language of provided text in TranslatePlus. |

### Service Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Summary](actions/get-account-summary.md) | read | Retrieves account summary and credit usage from TranslatePlus. |

### Service Status

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves API health status from TranslatePlus. |

### Subtitle Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Subtitles](actions/translate-subtitles.md) | create | Translates subtitle files in TranslatePlus while preserving timing. |

### Supported Languages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supported Languages](actions/get-supported-languages.md) | read | Retrieves supported languages and codes from TranslatePlus. |

### Translated File

| Action | Operation | Description |
| --- | --- | --- |
| [Download I18n File](actions/download-i18n-file.md) | read | Downloads a translated i18n file from TranslatePlus. |

### Translation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Text](actions/translate-text.md) | create | Translates text between languages in TranslatePlus. |

