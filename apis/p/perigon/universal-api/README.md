# <img src="https://images.mindcloud.co/apps/icons/images-2_1775752891477.png" alt="Perigon logo" width="28" height="28"> Perigon: Universal API

Perigon is a news intelligence API for searching articles, stories, sources, journalists, people, companies, topics, summaries, and Wikipedia content.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/perigon/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.perigon.io
- **Vendor API docs:** https://docs.perigon.io/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Articles](actions/search-articles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (14)

### Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Search Articles](actions/search-articles.md) | read | Finds news articles in Perigon by keywords and filters. |
| [Vector Search Articles](actions/vector-search-articles.md) | read | Finds Perigon articles by semantic similarity to a prompt. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Perigon by name, symbol, or domain. |

### Journalists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Journalist By ID](actions/get-journalist-by-id.md) | read | Retrieves a journalist profile from Perigon by ID. |
| [Search Journalists](actions/search-journalists.md) | read | Finds journalists in Perigon by name, source, or topic. |

### People

| Action | Operation | Description |
| --- | --- | --- |
| [Search People](actions/search-people.md) | read | Finds people in Perigon by name or Wikidata details. |

### Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Search Sources](actions/search-sources.md) | read | Finds media sources in Perigon by attributes and filters. |

### Stories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Story Counts](actions/get-story-counts.md) | read | Retrieves Perigon story counts grouped by filters or dimensions. |
| [Get Story History](actions/get-story-history.md) | read | Retrieves historical changes for Perigon stories over time. |
| [Search Stories](actions/search-stories.md) | read | Finds clustered news stories in Perigon by keywords and filters. |

### Summaries

| Action | Operation | Description |
| --- | --- | --- |
| [Search Summarizer](actions/search-summarizer.md) | read | Generates Perigon news summaries from a custom prompt. |

### Topics

| Action | Operation | Description |
| --- | --- | --- |
| [Search Topics](actions/search-topics.md) | read | Finds topics in Perigon by name or category. |

### Wikipedia

| Action | Operation | Description |
| --- | --- | --- |
| [Search Wikipedia](actions/search-wikipedia.md) | read | Finds Wikipedia pages through Perigon by text or metadata. |
| [Vector Search Wikipedia](actions/vector-search-wikipedia.md) | read | Finds Wikipedia pages by semantic similarity through Perigon. |

