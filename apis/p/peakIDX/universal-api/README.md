# <img src="https://images.mindcloud.co/apps/icons/peak-idx_1775502743110.png" alt="PeakIDX logo" width="28" height="28"> PeakIDX: Universal API

PeakIDX real-estate search and lead-management API covering search criteria, saved-search results, and lead synchronization for tenant websites.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peakIDX/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.peakidx.com/
- **Vendor API docs:** https://docs.peakidx.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Search Criteria](actions/get-search-criteria.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peakIDX/actions/get-search-criteria/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Search Results](actions/list-search-results.md) | read | Retrieves listings for a saved search in PeakIDX. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Lead](actions/create-or-update-lead.md) | create | Creates or updates a lead in PeakIDX. |
| [List New Leads](actions/list-new-leads.md) | read | Retrieves new leads from PeakIDX since the last sync. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Criteria](actions/get-search-criteria.md) | read | Retrieves configured search criteria from PeakIDX. |

