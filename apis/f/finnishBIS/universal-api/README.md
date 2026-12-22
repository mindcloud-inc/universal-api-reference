# <img src="https://images.mindcloud.co/apps/icons/favicon-avoindata-prh-fi-48x48_1777483247631.png" alt="Finnish BIS logo" width="28" height="28"> Finnish BIS: Universal API

Public Finnish Business Information System open-data API from the Finnish Patent and Registration Office (PRH) for searching Finnish companies, retrieving code-list descriptions, postal-code data, and the downloadable company register dataset.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/finnishBIS/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.prh.fi/en/index.html
- **Vendor API docs:** https://avoindata.prh.fi/opendata-ytj-api/v3/schema?lang=en

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Companies](actions/search-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnishBIS/actions/search-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Code List Description

| Action | Operation | Description |
| --- | --- | --- |
| [Get Code List Description](actions/get-code-list-description.md) | read | Retrieves code list details from Finnish BIS. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Finnish BIS. |

### Post Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Post Codes](actions/list-post-codes.md) | read | Retrieves postal code details from Finnish BIS. |

