# <img src="https://images.mindcloud.co/apps/icons/build-better_1774878203072.png" alt="BuildBetter logo" width="28" height="28"> BuildBetter: Universal API

Query calls, signals, people, companies, and documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/buildBetter/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://buildbetter.ai
- **Vendor API docs:** https://docs.buildbetter.ai/pages/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Recent Calls](actions/list-recent-calls.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildBetter/actions/list-recent-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call By ID](actions/get-call-by-id.md) | read |  |
| [Get Call Details With Participants](actions/get-call-details-with-participants.md) | read |  |
| [Get Call Transcript](actions/get-call-transcript.md) | read |  |
| [List Calls by Date Range](actions/list-calls-by-date-range.md) | read |  |
| [List Calls by Participant Email](actions/list-calls-by-participant-email.md) | read |  |
| [List Calls Paginated](actions/list-calls-paginated.md) | read |  |
| [List Recent Calls](actions/list-recent-calls.md) | read |  |
| [Search Calls By Title](actions/search-calls-by-title.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Get Company By ID](actions/get-company-by-id.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Search Companies By Name Or Domain](actions/search-companies-by-name-or-domain.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create |  |
| [Get Person By ID](actions/get-person-by-id.md) | read |  |
| [List People](actions/list-people.md) | read |  |
| [List People by Company](actions/list-people-by-company.md) | read |  |
| [Search People By Name](actions/search-people-by-name.md) | read |  |
| [Update Person](actions/update-person.md) | update |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversations](actions/list-conversations.md) | read |  |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signal By ID](actions/get-signal-by-id.md) | read |  |
| [List Recent Signals](actions/list-recent-signals.md) | read |  |
| [List Signals by Date Range](actions/list-signals-by-date-range.md) | read |  |
| [List Signals by Sentiment](actions/list-signals-by-sentiment.md) | read |  |
| [List Signals by Type](actions/list-signals-by-type.md) | read |  |
| [List Signals for Call](actions/list-signals-for-call.md) | read |  |
| [Search Signals By Summary Phrase](actions/search-signals-by-summary-phrase.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document By ID](actions/get-document-by-id.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read |  |

