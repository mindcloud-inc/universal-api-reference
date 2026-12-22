# <img src="https://images.mindcloud.co/apps/icons/favicon-developers-laratranslate-com-48x48_1777036668449.png" alt="Lara Translate logo" width="28" height="28"> Lara Translate: Universal API

Use Lara Translate's hosted MCP tool surface to translate text, detect language, and manage translation memories.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/laraTranslate/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://laratranslate.com
- **Vendor API docs:** https://developers.laratranslate.com/docs/getting-started-with-mcp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List supported languages](actions/list-supported-languages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/list-supported-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Language Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect language](actions/detect-language.md) | read | Detects the source language of text in Lara Translate. |

### Memory Import Job

| Action | Operation | Description |
| --- | --- | --- |
| [Check memory import status](actions/check-memory-import-status.md) | read | Retrieves the status of a Lara Translate memory import. |
| [Import TMX into memory](actions/import-tmx-into-memory.md) | create | Imports a TMX file into a Lara Translate memory. |

### Supported Language

| Action | Operation | Description |
| --- | --- | --- |
| [List supported languages](actions/list-supported-languages.md) | read | Retrieves supported languages from Lara Translate. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate text](actions/translate-text.md) | read | Translates text from one language to another in Lara Translate. |

### Translation Memory

| Action | Operation | Description |
| --- | --- | --- |
| [Create translation memory](actions/create-translation-memory.md) | create | Creates a new translation memory in Lara Translate. |
| [Delete translation memory](actions/delete-translation-memory.md) | delete | Deletes an existing translation memory from Lara Translate. |
| [List translation memories](actions/list-translation-memories.md) | read | Retrieves translation memories from Lara Translate. |
| [Rename translation memory](actions/rename-translation-memory.md) | update | Updates an existing translation memory in Lara Translate. |

### Translation Unit

| Action | Operation | Description |
| --- | --- | --- |
| [Add translation unit to memory](actions/add-translation-unit-to-memory.md) | create | Adds a translation unit to a Lara Translate memory. |
| [Delete translation unit from memory](actions/delete-translation-unit-from-memory.md) | delete | Deletes translation units from a Lara Translate memory. |

