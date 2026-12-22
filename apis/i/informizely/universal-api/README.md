# <img src="https://images.mindcloud.co/apps/icons/informizely-icon_1775578870525.jpeg" alt="Informizely logo" width="28" height="28"> Informizely: Universal API

Informizely is a customer feedback and survey platform with a REST Reporting API for retrieving site, survey, response, question, count, and statistics data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/informizely/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.informizely.com/
- **Vendor API docs:** https://www.informizely.com/help/report-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/informizely/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [List Questions](actions/list-questions.md) | read |  |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response Count](actions/get-response-count.md) | read |  |
| [List Responses](actions/list-responses.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read |  |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Survey Data](actions/get-all-survey-data.md) | read |  |
| [Get Survey Stats](actions/get-survey-stats.md) | read |  |
| [List Surveys](actions/list-surveys.md) | read |  |

