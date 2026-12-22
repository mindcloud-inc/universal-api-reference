# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1775159688729.png" alt="Simpleen Translation logo" width="28" height="28"> Simpleen Translation: Universal API

Translate software locale files with Simpleen's localization API and CLI.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simpleenTranslation/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://simpleen.io/
- **Vendor API docs:** https://simpleen.io/documentation/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Languages](actions/list-languages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleenTranslation/actions/list-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Creates a new file in Simpleen Translation. |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Simpleen Translation. |
| [Get File](actions/get-file.md) | read | Retrieves a file from Simpleen Translation. |
| [List Files](actions/list-files.md) | read | Retrieves files from Simpleen Translation. |
| [Update File](actions/update-file.md) | update | Updates an existing file in Simpleen Translation. |

### Glossary

| Action | Operation | Description |
| --- | --- | --- |
| [Create Glossary](actions/create-glossary.md) | create | Creates a new glossary in Simpleen Translation. |
| [Delete Glossary](actions/delete-glossary.md) | delete | Deletes an existing glossary from Simpleen Translation. |
| [Get Glossary](actions/get-glossary.md) | read | Retrieves a glossary from Simpleen Translation. |
| [List Glossaries](actions/list-glossaries.md) | read | Retrieves glossaries from Simpleen Translation. |
| [Update Glossary](actions/update-glossary.md) | update | Updates an existing glossary in Simpleen Translation. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [Get Language](actions/get-language.md) | read | Retrieves a language from Simpleen Translation. |
| [List Languages](actions/list-languages.md) | read | Retrieves languages from Simpleen Translation. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in Simpleen Translation. |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from Simpleen Translation. |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from Simpleen Translation. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from Simpleen Translation. |
| [Update Segment](actions/update-segment.md) | update | Updates an existing segment in Simpleen Translation. |

