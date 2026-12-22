# <img src="https://images.mindcloud.co/apps/icons/wiza_1773941771434.png" alt="Wiza logo" width="28" height="28"> Wiza: Universal API

Find and verify contact information for sales and recruiting prospects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wiza/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wiza.co
- **Vendor API docs:** https://docs.wiza.co

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiza/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Company Enrichment](actions/company-enrichment.md) | read | Retrieves enriched company data from Wiza. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Individual Reveal](actions/get-individual-reveal.md) | read | Retrieves an individual reveal from Wiza. |
| [Get List Contacts](actions/get-list-contacts.md) | read | Retrieves contacts for a Wiza list. |
| [Prospect Search](actions/prospect-search.md) | read | Finds the number of matching prospects in Wiza. |
| [Start Individual Reveal](actions/start-individual-reveal.md) | create | Starts an individual reveal in Wiza. |

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves your remaining Wiza credits. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Continue Prospect Search](actions/continue-prospect-search.md) | create | Continues a previous prospect search in Wiza. |
| [Create List](actions/create-list.md) | create | Creates a Wiza list of people to enrich. |
| [Create Prospect List](actions/create-prospect-list.md) | create | Creates a Wiza prospect list from filters. |
| [Get List](actions/get-list.md) | read | Retrieves a Wiza list by ID. |

