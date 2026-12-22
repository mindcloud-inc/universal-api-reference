# <img src="https://images.mindcloud.co/apps/icons/rosette-icon_1776196677133.jpeg" alt="Rosette Text Analytics logo" width="28" height="28"> Rosette Text Analytics: Universal API

Analyze text with Rosette endpoints for language detection, tokenization, entity extraction, sentiment, topics, semantic vectors, and identity matching.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rosetteTextAnalytics/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.babelstreet.com
- **Vendor API docs:** https://docs.babelstreet.com/en/index-en.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Status](actions/check-api-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/check-api-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Morphology](actions/analyze-morphology.md) | read |  |
| [Analyze Sentiment](actions/analyze-sentiment.md) | read |  |
| [Check API Status](actions/check-api-status.md) | read |  |
| [Compare Address Similarity](actions/compare-address-similarity.md) | read |  |
| [Compare Name Similarity](actions/compare-name-similarity.md) | read |  |
| [Deduplicate Names](actions/deduplicate-names.md) | read |  |
| [Extract Entities](actions/extract-entities.md) | read |  |
| [Extract Topics](actions/extract-topics.md) | read |  |
| [Find Semantically Similar Terms](actions/find-semantically-similar-terms.md) | read |  |
| [Generate Semantic Vector](actions/generate-semantic-vector.md) | read |  |
| [Get API Information](actions/get-api-information.md) | read |  |
| [Identify Language](actions/identify-language.md) | read |  |
| [List Address Similarity Languages](actions/list-address-similarity-languages.md) | read |  |
| [List Entity Extraction Languages](actions/list-entity-extraction-languages.md) | read |  |
| [List Language Identification Languages](actions/list-language-identification-languages.md) | read |  |
| [List Morphology Languages](actions/list-morphology-languages.md) | read |  |
| [List Name Deduplication Languages](actions/list-name-deduplication-languages.md) | read |  |
| [List Name Similarity Languages](actions/list-name-similarity-languages.md) | read |  |
| [List Name Translation Languages](actions/list-name-translation-languages.md) | read |  |
| [List Sentence Splitting Languages](actions/list-sentence-splitting-languages.md) | read |  |
| [List Tokenization Languages](actions/list-tokenization-languages.md) | read |  |
| [Split Sentences](actions/split-sentences.md) | read |  |
| [Tokenize Text](actions/tokenize-text.md) | read |  |
| [Translate Name](actions/translate-name.md) | read |  |

