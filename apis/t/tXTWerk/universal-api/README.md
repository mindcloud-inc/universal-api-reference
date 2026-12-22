# <img src="https://images.mindcloud.co/apps/icons/t-xtwerk_1776269890423.png" alt="TXT Werk logo" width="28" height="28"> TXT Werk: Universal API

Analyze text for entities, tags, categories, dates, and measures

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tXTWerk/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ontolux.de
- **Vendor API docs:** https://services.txtwerk.de/ws/documentation/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Analyze Text](actions/analyze-text.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "services": "string"
  }
}'
```

## Actions (18)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Annotated Entities](actions/analyze-annotated-entities.md) | read | Retrieves annotated entities from text in TXT Werk. |
| [Analyze Entity Candidates](actions/analyze-entity-candidates.md) | read | Retrieves entity candidates from text in TXT Werk. |
| [Analyze HTML Article Authors](actions/analyze-html-article-authors.md) | read | Retrieves article authors from HTML in TXT Werk. |
| [Analyze HTML Article Bundle](actions/analyze-html-article-bundle.md) | read | Analyzes an HTML article bundle in TXT Werk. |
| [Analyze Metadata-Enriched Entities](actions/analyze-metadata-enriched-entities.md) | read | Retrieves metadata-enriched entities from text in TXT Werk. |
| [Analyze Named Entities](actions/analyze-named-entities.md) | read | Retrieves named entities from text in TXT Werk. |
| [Analyze Text](actions/analyze-text.md) | read | Analyzes text content in TXT Werk. |
| [Analyze Top Entities](actions/analyze-top-entities.md) | read | Retrieves top entities from text in TXT Werk. |
| [Analyze Weighted Document Bundle](actions/analyze-weighted-document-bundle.md) | read | Analyzes a weighted document bundle in TXT Werk. |
| [Classify Categories](actions/classify-categories.md) | read | Retrieves categories from text in TXT Werk. |
| [Extract Dates](actions/extract-dates.md) | read | Retrieves dates from text in TXT Werk. |
| [Extract Lexicon Entities](actions/extract-lexicon-entities.md) | read | Retrieves lexicon entities from text in TXT Werk. |
| [Extract Lexicon Tags](actions/extract-lexicon-tags.md) | read | Retrieves lexicon tags from text in TXT Werk. |
| [Extract Measures](actions/extract-measures.md) | read | Retrieves measures from text in TXT Werk. |
| [Extract NER Entities](actions/extract-ner-entities.md) | read | Retrieves NER entities from text in TXT Werk. |
| [Extract Tags](actions/extract-tags.md) | read | Retrieves tags from text in TXT Werk. |
| [Extract Tags With Title And Teaser](actions/extract-tags-with-title-and-teaser.md) | read | Retrieves tags from text using title and teaser in TXT Werk. |
| [Generate Fingerprints](actions/generate-fingerprints.md) | read | Generates document fingerprints from text in TXT Werk. |

