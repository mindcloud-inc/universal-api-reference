# <img src="https://images.mindcloud.co/apps/icons/olostep_1774290111004.png" alt="Olostep logo" width="28" height="28"> Olostep: Universal API

Search, scrape, crawl, and structure web data with Olostep's Web Data API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/olostep/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.olostep.com
- **Vendor API docs:** https://docs.olostep.com/api-reference/common/object-oriented

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Answer](actions/get-answer.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/olostep/actions/get-answer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "answerId": "answer_123"
  }
}'
```

## Actions (23)

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Answer](actions/create-answer.md) | create | Creates a new answer in Olostep. |
| [Get Answer](actions/get-answer.md) | read | Retrieves details for an answer in Olostep. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch](actions/create-batch.md) | create | Creates a new batch in Olostep. |
| [Get Batch](actions/get-batch.md) | read | Retrieves details for a batch in Olostep. |

### Batch Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Batch Items](actions/list-batch-items.md) | read | Retrieves items from an Olostep batch. |

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Content](actions/retrieve-content.md) | read | Retrieves content by retrieve ID from Olostep. |

### Crawl

| Action | Operation | Description |
| --- | --- | --- |
| [Create Crawl](actions/create-crawl.md) | create | Creates a new crawl in Olostep. |
| [Get Crawl](actions/get-crawl.md) | read | Retrieves details for a crawl in Olostep. |

### Crawl Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Crawl Pages](actions/list-crawl-pages.md) | read | Retrieves pages from an Olostep crawl. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Complete File Upload](actions/complete-file-upload.md) | update | Completes a file upload in Olostep. |
| [Create File Upload](actions/create-file-upload.md) | create | Creates a new file upload in Olostep. |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Olostep. |
| [Get File](actions/get-file.md) | read | Retrieves details for a file in Olostep. |

### Map

| Action | Operation | Description |
| --- | --- | --- |
| [Create Map](actions/create-map.md) | create | Creates a new map in Olostep. |
| [Get Map](actions/get-map.md) | read | Retrieves details for a map in Olostep. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create | Creates a new schedule in Olostep. |
| [Delete Schedule](actions/delete-schedule.md) | delete | Deletes an existing schedule from Olostep. |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves details for a schedule in Olostep. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves schedules from Olostep. |

### Scrape

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scrape](actions/create-scrape.md) | create | Creates a new scrape in Olostep. |
| [Get Scrape](actions/get-scrape.md) | read | Retrieves details for a scrape in Olostep. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Create Search](actions/create-search.md) | create | Creates a new search in Olostep. |
| [Get Search](actions/get-search.md) | read | Retrieves details for a search in Olostep. |

