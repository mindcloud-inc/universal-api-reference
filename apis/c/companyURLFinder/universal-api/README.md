# <img src="https://images.mindcloud.co/apps/icons/company-urlfinder_1774903914875.png" alt="Company URL Finder logo" width="28" height="28"> Company URL Finder: Universal API

Convert company names into verified website domains and domains into company names using Company URL Finder's company enrichment API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/companyURLFinder/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://companyurlfinder.com/
- **Vendor API docs:** https://apidocs.companyurlfinder.com/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Company Query to LinkedIn URL](actions/company-query-to-linkedin-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/company-query-to-linkedin-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (3)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Company Query to LinkedIn URL](actions/company-query-to-linkedin-url.md) | read | Finds a company's LinkedIn URL in Company URL Finder. |
| [Get Company Name by Domain](actions/get-company-name-by-domain.md) | read | Finds a company name in Company URL Finder by domain. |
| [Get Domain by Company Name](actions/get-domain-by-company-name.md) | read | Finds a company's domain in Company URL Finder by company name. |

