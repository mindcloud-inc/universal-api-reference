# <img src="https://images.mindcloud.co/apps/icons/b-cgov-news_1776282290418.png" alt="BC Gov News logo" width="28" height="28"> BC Gov News: Universal API

Read BC government news releases, factsheets, and ministry or topic RSS feeds from the official BC Gov News site.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bCGovNews/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://news.gov.bc.ca/
- **Vendor API docs:** https://news.gov.bc.ca/connect

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agriculture and Food News](actions/list-agriculture-and-food-news.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bCGovNews/actions/list-agriculture-and-food-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [List Agriculture and Food News](actions/list-agriculture-and-food-news.md) | read | Retrieves Agriculture and Food announcements from BC Gov News. |
| [List Attorney General News](actions/list-attorney-general-news.md) | read | Retrieves Attorney General announcements from BC Gov News. |
| [List BC Coroners Service News](actions/list-bc-coroners-service-news.md) | read | Retrieves BC Coroners Service announcements from BC Gov News. |
| [List BC Gov News](actions/list-bc-gov-news.md) | read | Retrieves the latest announcements from BC Gov News. |
| [List Children and Family Development News](actions/list-children-and-family-development-news.md) | read | Retrieves Children and Family Development announcements from BC Gov News. |
| [List Citizens Services News](actions/list-citizens-services-news.md) | read | Retrieves Citizens Services announcements from BC Gov News. |
| [List CleanBC News](actions/list-clean-bc-news.md) | read | Retrieves CleanBC announcements from BC Gov News. |
| [List Economy News](actions/list-economy-news.md) | read | Retrieves economy announcements from BC Gov News. |
| [List Education and Child Care News](actions/list-education-and-child-care-news.md) | read | Retrieves Education and Child Care announcements from BC Gov News. |
| [List Emergency Management and Climate Readiness News](actions/list-emergency-management-and-climate-readiness-news.md) | read | Retrieves Emergency Management and Climate Readiness announcements from BC Gov News. |
| [List Energy and Climate Solutions News](actions/list-energy-and-climate-solutions-news.md) | read | Retrieves Energy and Climate Solutions announcements from BC Gov News. |
| [List Environment and Parks News](actions/list-environment-and-parks-news.md) | read | Retrieves Environment and Parks announcements from BC Gov News. |
| [List Factsheets and Opinion Editorials](actions/list-factsheets-and-opinion-editorials.md) | read | Retrieves factsheets and opinion editorials from BC Gov News. |
| [List Finance News](actions/list-finance-news.md) | read | Retrieves finance announcements from BC Gov News. |
| [List Forests News](actions/list-forests-news.md) | read | Retrieves forests announcements from BC Gov News. |
| [List Government Operations News](actions/list-government-operations-news.md) | read | Retrieves Government Operations announcements from BC Gov News. |
| [List Health News](actions/list-health-news.md) | read | Retrieves health announcements from BC Gov News. |
| [List Housing and Municipal Affairs News](actions/list-housing-and-municipal-affairs-news.md) | read | Retrieves Housing and Municipal Affairs announcements from BC Gov News. |
| [List Indigenous Relations and Reconciliation News](actions/list-indigenous-relations-and-reconciliation-news.md) | read | Retrieves Indigenous Relations and Reconciliation announcements from BC Gov News. |
| [List Infrastructure News](actions/list-infrastructure-news.md) | read | Retrieves infrastructure announcements from BC Gov News. |
| [List Intergovernmental Relations Secretariat News](actions/list-intergovernmental-relations-secretariat-news.md) | read | Retrieves Intergovernmental Relations Secretariat announcements from BC Gov News. |
| [List Jobs and Economic Growth News](actions/list-jobs-and-economic-growth-news.md) | read | Retrieves Jobs and Economic Growth announcements from BC Gov News. |
| [List Labour News](actions/list-labour-news.md) | read | Retrieves labour announcements from BC Gov News. |
| [List Mining and Critical Minerals News](actions/list-mining-and-critical-minerals-news.md) | read | Retrieves Mining and Critical Minerals announcements from BC Gov News. |
| [List Office of the Premier News](actions/list-office-of-the-premier-news.md) | read | Retrieves Office of the Premier announcements from BC Gov News. |
| [List Post-Secondary Education and Future Skills News](actions/list-post-secondary-education-and-future-skills-news.md) | read | Retrieves Post-Secondary Education and Future Skills announcements from BC Gov News. |
| [List Public Safety and Solicitor General News](actions/list-public-safety-and-solicitor-general-news.md) | read | Retrieves Public Safety and Solicitor General announcements from BC Gov News. |
| [List Social Development and Poverty Reduction News](actions/list-social-development-and-poverty-reduction-news.md) | read | Retrieves Social Development and Poverty Reduction announcements from BC Gov News. |
| [List Tourism Arts Culture and Sport News](actions/list-tourism-arts-culture-and-sport-news.md) | read | Retrieves Tourism Arts Culture and Sport announcements from BC Gov News. |
| [List Transportation and Transit News](actions/list-transportation-and-transit-news.md) | read | Retrieves Transportation and Transit announcements from BC Gov News. |

