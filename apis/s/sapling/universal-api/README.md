# <img src="https://images.mindcloud.co/apps/icons/sapling-128x128_1775075096279.png" alt="Sapling logo" width="28" height="28"> Sapling: Universal API

AI writing and language-processing API for grammar checking, autocomplete, paraphrasing, summarization, semantic search, and usage reporting.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sapling/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sapling.ai/
- **Vendor API docs:** https://sapling.ai/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Dictionary Entries](actions/list-dictionary-entries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/list-dictionary-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Ai Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect AI-Generated Text](actions/detect-ai-generated-text.md) | read | Detects whether text is AI-generated with Sapling. |

### Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Completion](actions/accept-completion.md) | update | Records an accepted autocomplete completion in Sapling. |
| [Get Autocomplete](actions/get-autocomplete.md) | read | Retrieves autocomplete suggestions for text from Sapling. |

### Custom Mapping

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Mapping](actions/add-custom-mapping.md) | create | Adds a custom mapping in Sapling. |
| [List Custom Mappings](actions/list-custom-mappings.md) | read | Retrieves configured custom mappings from Sapling. |
| [Remove Custom Mapping](actions/remove-custom-mapping.md) | delete | Deletes a custom mapping from Sapling. |

### Dictionary Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Add Dictionary Entry](actions/add-dictionary-entry.md) | create | Adds a custom dictionary entry in Sapling. |
| [List Dictionary Entries](actions/list-dictionary-entries.md) | read | Retrieves custom dictionary entries from Sapling. |
| [Remove Dictionary Entry](actions/remove-dictionary-entry.md) | delete | Deletes a dictionary entry from Sapling. |

### Edit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Edits](actions/get-edits.md) | read | Retrieves grammar edits for text from Sapling. |
| [Get Spellcheck Suggestions](actions/get-spellcheck-suggestions.md) | read | Retrieves spellcheck suggestions for text from Sapling. |

### Profanity Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Profanity](actions/detect-profanity.md) | read | Detects profanity in text with Sapling. |

### Rephrase Result

| Action | Operation | Description |
| --- | --- | --- |
| [Expand Text](actions/expand-text.md) | read | Expands text with additional detail using Sapling. |
| [Formalize Text](actions/formalize-text.md) | read | Rewrites text in a more formal style with Sapling. |
| [Rewrite in Active Voice](actions/rewrite-in-active-voice.md) | read | Rewrites text in active voice with Sapling. |
| [Split Sentences](actions/split-sentences.md) | read | Splits text into shorter sentences with Sapling. |

### Sentiment Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Sentiment](actions/analyze-sentiment.md) | read | Analyzes sentiment in text with Sapling. |

### Similar Terms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Similar Terms](actions/get-similar-terms.md) | read | Retrieves similar terms for text from Sapling. |

### Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Text](actions/summarize-text.md) | read | Summarizes input text into shorter output with Sapling. |

### Tone Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Tone](actions/detect-tone.md) | read | Detects tone in text with Sapling. |

