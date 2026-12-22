# <img src="https://images.mindcloud.co/apps/icons/ar-xiv_1776266428156.png" alt="arXiv logo" width="28" height="28"> arXiv: Universal API

Search and retrieve scholarly paper metadata from the public arXiv API, including articles, authors, categories, submission dates, and feed-level result metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/arXiv/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://arxiv.org
- **Vendor API docs:** https://info.arxiv.org/help/api/user-manual.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Papers](actions/search-papers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arXiv/actions/search-papers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchQuery": "all:transformer"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Filter ID List By Search Query](actions/filter-id-list-by-search-query.md) | read | Finds arXiv papers from an ID list matching a query. |
| [Get Paper By ID](actions/get-paper-by-id.md) | read | Retrieves a paper from arXiv by ID. |
| [Get Papers By ID List](actions/get-papers-by-id-list.md) | read | Retrieves papers from arXiv by ID list. |
| [List Recently Submitted Papers](actions/list-recently-submitted-papers.md) | read | Lists recently submitted papers in arXiv. |
| [List Recently Submitted Papers Ascending](actions/list-recently-submitted-papers-ascending.md) | read | Lists recently submitted arXiv papers oldest first. |
| [List Recently Updated Papers](actions/list-recently-updated-papers.md) | read | Lists recently updated papers in arXiv. |
| [List Recently Updated Papers Ascending](actions/list-recently-updated-papers-ascending.md) | read | Lists recently updated arXiv papers oldest first. |
| [Search Papers](actions/search-papers.md) | read | Finds papers in arXiv by search query. |
| [Search Papers By Abstract](actions/search-papers-by-abstract.md) | read | Finds papers in arXiv by abstract. |
| [Search Papers By Author](actions/search-papers-by-author.md) | read | Finds papers in arXiv by author. |
| [Search Papers By Category](actions/search-papers-by-category.md) | read | Finds papers in arXiv by category. |
| [Search Papers By Comment](actions/search-papers-by-comment.md) | read | Finds papers in arXiv by comment. |
| [Search Papers By Identifier](actions/search-papers-by-identifier.md) | read | Finds papers in arXiv by identifier. |
| [Search Papers By Journal Reference](actions/search-papers-by-journal-reference.md) | read | Finds papers in arXiv by journal reference. |
| [Search Papers By Relevance Ascending](actions/search-papers-by-relevance-ascending.md) | read | Finds papers in arXiv by ascending relevance. |
| [Search Papers By Relevance Descending](actions/search-papers-by-relevance-descending.md) | read | Finds papers in arXiv by descending relevance. |
| [Search Papers By Report Number](actions/search-papers-by-report-number.md) | read | Finds papers in arXiv by report number. |
| [Search Papers By Title](actions/search-papers-by-title.md) | read | Finds papers in arXiv by title. |
| [Search Papers With Boolean Query](actions/search-papers-with-boolean-query.md) | read | Finds papers in arXiv using a Boolean query. |
| [Search Papers With Submitted Date Filter](actions/search-papers-with-submitted-date-filter.md) | read | Finds papers in arXiv by submitted date range. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Search Papers By Exact Phrase](actions/search-papers-by-exact-phrase.md) | read | Finds papers in arXiv by exact phrase. |
| [Search Papers With AND Query](actions/search-papers-with-and-query.md) | read | Finds papers in arXiv using an AND query. |
| [Search Papers With ANDNOT Query](actions/search-papers-with-andnot-query.md) | read | Finds papers in arXiv using an ANDNOT query. |
| [Search Papers With Grouped Query](actions/search-papers-with-grouped-query.md) | read | Finds papers in arXiv using a grouped query. |
| [Search Papers With OR Query](actions/search-papers-with-or-query.md) | read | Finds papers in arXiv using an OR query. |

