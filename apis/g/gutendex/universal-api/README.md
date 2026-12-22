# Gutendex: Universal API

Public JSON API for Project Gutenberg ebook metadata and catalog search via Gutendex.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gutendex/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gutendex.com/
- **Vendor API docs:** https://gutendex.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Book](actions/get-book.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gutendex/actions/get-book/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookId": 1
  }
}'
```

## Actions (15)

### Book

| Action | Operation | Description |
| --- | --- | --- |
| [Get Book](actions/get-book.md) | read | Retrieves book details from Gutendex. |
| [List Books](actions/list-books.md) | read | Retrieves books from Gutendex. |
| [List Books By Author End Year](actions/list-books-by-author-end-year.md) | read | Finds books in Gutendex by author end year. |
| [List Books By Author Start Year](actions/list-books-by-author-start-year.md) | read | Finds books in Gutendex by author start year. |
| [List Books By Author Year Range](actions/list-books-by-author-year-range.md) | read | Finds books in Gutendex by author year range. |
| [List Books By Copyright Status](actions/list-books-by-copyright-status.md) | read | Finds books in Gutendex by copyright status. |
| [List Books By IDs](actions/list-books-by-ids.md) | read | Finds books in Gutendex by Project Gutenberg IDs. |
| [List Books By Languages](actions/list-books-by-languages.md) | read | Finds books in Gutendex by language. |
| [List Books By MIME Type](actions/list-books-by-mime-type.md) | read | Finds books in Gutendex by MIME type. |
| [List Books By Topic](actions/list-books-by-topic.md) | read | Finds books in Gutendex by topic. |
| [List Copyrighted Books](actions/list-copyrighted-books.md) | read | Retrieves copyrighted books from Gutendex. |
| [List Newest Books](actions/list-newest-books.md) | read | Retrieves the newest books from Gutendex. |
| [List Oldest Books](actions/list-oldest-books.md) | read | Retrieves the oldest books from Gutendex. |
| [List Public Domain Books](actions/list-public-domain-books.md) | read | Retrieves public domain books from Gutendex. |
| [Search Books](actions/search-books.md) | read | Finds books in Gutendex by title or author search. |

