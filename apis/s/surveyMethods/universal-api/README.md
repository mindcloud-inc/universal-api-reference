# <img src="https://images.mindcloud.co/apps/icons/survey-methods-icon_1777319518600.jpeg" alt="SurveyMethods logo" width="28" height="28"> SurveyMethods: Universal API

SurveyMethods is an online survey platform for creating surveys, collecting responses, managing contacts and groups, and automating survey workflows through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/surveyMethods/latest
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://surveymethods.com
- **Vendor API docs:** https://surveymethods.com/images/pdfs/surveymethodsapidocumentv1.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Completed Response Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Completed Response Summaries](actions/list-completed-response-summaries.md) | read |  |

### Email List

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Lists](actions/list-email-lists.md) | read |  |

### Email List Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Email List Contacts](actions/list-email-list-contacts.md) | read |  |

### Email Response Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Response Summaries](actions/list-email-response-summaries.md) | read |  |

### Master Opt-out Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Master Opt-Out Emails](actions/list-master-opt-out-emails.md) | read |  |

### Newsletter Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Newsletter Codes](actions/list-newsletter-codes.md) | read |  |

### Partial Response Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Partial Response Summaries](actions/list-partial-response-summaries.md) | read |  |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response](actions/get-response.md) | read |  |

### Response Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Response Codes](actions/list-response-codes.md) | read |  |

### Response Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response Dashboard](actions/get-response-dashboard.md) | read |  |

### Response Question

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response Question](actions/get-response-question.md) | read |  |

### Response Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Response Summaries](actions/list-response-summaries.md) | read |  |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey](actions/get-survey.md) | read |  |
| [List Surveys](actions/list-surveys.md) | read |  |

### Survey Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Codes](actions/list-survey-codes.md) | read |  |

### User Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read |  |

### User Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate User](actions/validate-user.md) | read |  |

### Web Response Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Web Response Summaries](actions/list-web-response-summaries.md) | read |  |

