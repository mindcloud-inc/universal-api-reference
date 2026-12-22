# <img src="https://images.mindcloud.co/apps/icons/survicate_1774025396883.png" alt="Survicate logo" width="28" height="28"> Survicate: Universal API

Access Survicate Data Export API surveys, responses, respondents, and personal-data endpoints from MindCloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/survicate/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://survicate.com/
- **Vendor API docs:** https://developers.survicate.com/data-export/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survicate/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Personal Data

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Personal Data By Email](actions/delete-personal-data-by-email.md) | delete | Deletes personal data by email from Survicate. |
| [Get Personal Data Counters](actions/get-personal-data-counters.md) | read | Retrieves personal data counts by email from Survicate. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Questions](actions/list-survey-questions.md) | read | Retrieves questions from a specific Survicate survey. |

### Respondent Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Respondent Attributes](actions/list-respondent-attributes.md) | read | Retrieves attributes for a specific Survicate respondent. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response](actions/get-response.md) | read | Retrieves a specific survey response from Survicate. |
| [List Respondent Responses](actions/list-respondent-responses.md) | read | Retrieves responses from a specific Survicate respondent. |
| [List Survey Responses](actions/list-survey-responses.md) | read | Retrieves responses for a specific Survicate survey. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey](actions/get-survey.md) | read | Retrieves a specific survey from Survicate. |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from your Survicate workspace. |

