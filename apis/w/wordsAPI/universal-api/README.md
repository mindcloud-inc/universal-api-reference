# <img src="https://images.mindcloud.co/apps/icons/words-api_1776006227286.png" alt="WordsAPI logo" width="28" height="28"> WordsAPI: Universal API

Dictionary and lexical lookup actions for WordsAPI via RapidAPI.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wordsAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.wordsapi.com/docs/
- **Vendor API docs:** https://www.wordsapi.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Word](actions/get-word.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wordsAPI/actions/get-word/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "word": "soliloquy"
  }
}'
```

## Actions (29)

### Word

| Action | Operation | Description |
| --- | --- | --- |
| [Get Also](actions/get-also.md) | read | Retrieves related phrases for a word from WordsAPI. |
| [Get Antonyms](actions/get-antonyms.md) | read | Retrieves antonyms for a word from WordsAPI. |
| [Get Definitions](actions/get-definitions.md) | read | Retrieves definitions for a word from WordsAPI. |
| [Get Entails](actions/get-entails.md) | read | Retrieves implied words for a word from WordsAPI. |
| [Get Examples](actions/get-examples.md) | read | Retrieves example sentences for a word from WordsAPI. |
| [Get Has Categories](actions/get-has-categories.md) | read | Retrieves subcategories for a word from WordsAPI. |
| [Get Has Instances](actions/get-has-instances.md) | read | Retrieves named instances of a word from WordsAPI. |
| [Get Has Members](actions/get-has-members.md) | read | Retrieves group members for a word from WordsAPI. |
| [Get Has Parts](actions/get-has-parts.md) | read | Retrieves component parts for a word from WordsAPI. |
| [Get Has Substances](actions/get-has-substances.md) | read | Retrieves substances contained in a word from WordsAPI. |
| [Get Has Types](actions/get-has-types.md) | read | Retrieves more specific terms for a word from WordsAPI. |
| [Get Has Usages](actions/get-has-usages.md) | read | Retrieves domain examples for a word from WordsAPI. |
| [Get In Category](actions/get-in-category.md) | read | Retrieves categories for a word from WordsAPI. |
| [Get In Region](actions/get-in-region.md) | read | Retrieves regions where a word is used from WordsAPI. |
| [Get Instance Of](actions/get-instance-of.md) | read | Retrieves broader classes for a word from WordsAPI. |
| [Get Member Of](actions/get-member-of.md) | read | Retrieves groups that a word belongs to from WordsAPI. |
| [Get Part Of](actions/get-part-of.md) | read | Retrieves larger wholes for a word from WordsAPI. |
| [Get Pertains To](actions/get-pertains-to.md) | read | Retrieves related concepts for a word from WordsAPI. |
| [Get Random Word](actions/get-random-word.md) | read | Retrieves a random word from WordsAPI. |
| [Get Region Of](actions/get-region-of.md) | read | Retrieves words used in a region from WordsAPI. |
| [Get Rhymes](actions/get-rhymes.md) | read | Retrieves rhyming words for a word from WordsAPI. |
| [Get Similar To](actions/get-similar-to.md) | read | Retrieves similar words for a word from WordsAPI. |
| [Get Substance Of](actions/get-substance-of.md) | read | Retrieves substances that a word is part of from WordsAPI. |
| [Get Synonyms](actions/get-synonyms.md) | read | Retrieves synonyms for a word from WordsAPI. |
| [Get Type Of](actions/get-type-of.md) | read | Retrieves broader terms for a word from WordsAPI. |
| [Get Usage Of](actions/get-usage-of.md) | read | Retrieves usage domains for a word from WordsAPI. |
| [Get Word](actions/get-word.md) | read | Retrieves full details for a word from WordsAPI. |

### Word Frequency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Frequency](actions/get-frequency.md) | read | Retrieves frequency data for a word from WordsAPI. |

### Word Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Words](actions/search-words.md) | read | Finds words in WordsAPI by search criteria. |

