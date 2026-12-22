# <img src="https://images.mindcloud.co/apps/icons/clip-path-group-1_1781651056969.png" alt="Datumbox logo" width="28" height="28"> Datumbox: Universal API

Datumbox is a machine learning text-analysis API for language detection, sentiment analysis, topic classification, keyword extraction, text extraction, and document similarity.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/datumbox/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.datumbox.com
- **Vendor API docs:** https://www.datumbox.com/files/API-Documentation-1.0v.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Language Detection](actions/language-detection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/language-detection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Enter the text to analyze for language detection."
  }
}'
```

## Actions (13)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Topic Classification](actions/topic-classification.md) | read | Classifies a document's topic in Datumbox. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Adult Content Detection](actions/adult-content-detection.md) | read | Detects adult content in a document with Datumbox. |
| [Commercial Detection](actions/commercial-detection.md) | read | Detects commercial intent in a document with Datumbox. |
| [Document Similarity](actions/document-similarity.md) | read | Compares two documents for similarity in Datumbox. |
| [Educational Detection](actions/educational-detection.md) | read | Detects educational intent in a document with Datumbox. |
| [Language Detection](actions/language-detection.md) | read | Detects a document's language in Datumbox. |
| [Readability Assessment](actions/readability-assessment.md) | read | Assesses a document's readability in Datumbox. |
| [Sentiment Analysis](actions/sentiment-analysis.md) | read | Analyzes sentiment for a document in Datumbox. |
| [Spam Detection](actions/spam-detection.md) | read | Detects spam in a document with Datumbox. |
| [Subjectivity Analysis](actions/subjectivity-analysis.md) | read | Analyzes a document's subjectivity in Datumbox. |
| [Text Extraction](actions/text-extraction.md) | read | Extracts clear text from HTML in Datumbox. |
| [Twitter Sentiment Analysis](actions/twitter-sentiment-analysis.md) | read | Analyzes sentiment for a tweet in Datumbox. |

### Keywords

| Action | Operation | Description |
| --- | --- | --- |
| [Keyword Extraction](actions/keyword-extraction.md) | read | Extracts keywords from a document in Datumbox. |

