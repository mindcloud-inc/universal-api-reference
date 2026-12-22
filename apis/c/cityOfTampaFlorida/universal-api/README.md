# <img src="https://images.mindcloud.co/apps/icons/city-of-tampa-florida_1776452708369.png" alt="City of Tampa, Florida logo" width="28" height="28"> City of Tampa, Florida: Universal API

Browse Tampa events, news, meetings, and public service feeds

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cityOfTampaFlorida/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tampa.gov/
- **Vendor API docs:** https://www.tampa.gov/info/rss-feeds

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Collection](actions/get-collection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/get-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string"
  }
}'
```

## Actions (20)

### Calendar Feed Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Feed Items](actions/list-calendar-feed-items.md) | read | Retrieves calendar feed items from City of Tampa, Florida. |

### Collection Aggregation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Aggregations](actions/get-collection-aggregations.md) | read | Retrieves collection aggregations from City of Tampa, Florida. |

### Collection Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Item](actions/get-collection-item.md) | read | Retrieves a collection item from City of Tampa, Florida. |
| [List Collection Items](actions/list-collection-items.md) | read | Retrieves collection items from City of Tampa, Florida. |

### Connected Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Connected Records](actions/list-connected-records.md) | read | Retrieves connected records from City of Tampa, Florida. |

### Construction Project News Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Construction Project News Feed Items](actions/list-construction-project-news-feed-items.md) | read | Retrieves construction project news feed items from City of Tampa, Florida. |

### Contract Administration News Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Contract Administration News Feed Items](actions/list-contract-administration-news-feed-items.md) | read | Retrieves contract administration news feed items from City of Tampa, Florida. |

### Data Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection](actions/get-collection.md) | read | Retrieves a data collection from City of Tampa, Florida. |
| [List Data Collections](actions/list-data-collections.md) | read | Retrieves data collections from City of Tampa, Florida. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List All Events](actions/list-all-events.md) | read | Retrieves all events from City of Tampa, Florida. |
| [List Events By Type](actions/list-events-by-type.md) | read | Retrieves events by type from City of Tampa, Florida. |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Types](actions/list-event-types.md) | read | Retrieves event types from City of Tampa, Florida. |

### Job Opening

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Openings](actions/list-job-openings.md) | read | Retrieves job openings from City of Tampa, Florida. |

### News Item

| Action | Operation | Description |
| --- | --- | --- |
| [List News Feed Items](actions/list-news-feed-items.md) | read | Retrieves news feed items from City of Tampa, Florida. |

### Police Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Police Events](actions/list-police-events.md) | read | Retrieves police events from City of Tampa, Florida. |

### Police News Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Police News Feed Items](actions/list-police-news-feed-items.md) | read | Retrieves police news feed items from City of Tampa, Florida. |

### Queryable Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Queryables](actions/get-collection-queryables.md) | read | Retrieves collection queryable fields from City of Tampa, Florida. |

### Related Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Related Records](actions/list-related-records.md) | read | Retrieves related records from City of Tampa, Florida. |

### Search Api Capability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search API Conformance](actions/get-search-api-conformance.md) | read | Retrieves Search API conformance details from City of Tampa, Florida. |

### Search Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Catalog](actions/get-search-catalog.md) | read | Retrieves the search catalog from City of Tampa, Florida. |

