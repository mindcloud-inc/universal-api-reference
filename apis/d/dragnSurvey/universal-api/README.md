# <img src="https://images.mindcloud.co/apps/icons/f03218f6-a3f1-4649-bb2c-0c90362e6ec7_1774873475427.png" alt="Drag'n Survey logo" width="28" height="28"> Drag'n Survey: Universal API

Access Drag'n Survey surveys, collectors, respondents, reports, questions, and webhooks through the official Drag'n Survey REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dragnSurvey/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dragnsurvey.com
- **Vendor API docs:** https://developer.dragnsurvey.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dragnSurvey/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Collector

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey Collector](actions/create-survey-collector.md) | create | Creates a collector for a Drag'n Survey survey. |
| [Delete Collector](actions/delete-collector.md) | delete | Deletes a collector from Drag'n Survey. |
| [Get Collector](actions/get-collector.md) | read | Retrieves a collector from Drag'n Survey by ID. |
| [List Survey Collectors](actions/list-survey-collectors.md) | read | Retrieves collectors for a Drag'n Survey survey. |
| [Update Collector](actions/update-collector.md) | update | Updates a collector in Drag'n Survey. |

### Collector Auth Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collector Custom Links](actions/create-collector-custom-links.md) | create | Creates respondent identification links for a Drag'n Survey collector. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Drag'n Survey by ID. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Get Question Definition](actions/get-question-definition.md) | read | Retrieves a question definition from Drag'n Survey. |

### Question Response

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Question Responses](actions/retrieve-question-responses.md) | read | Retrieves responses for a Drag'n Survey question. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | read | Retrieves a report from Drag'n Survey by ID. |

### Respondent

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Respondent](actions/delete-respondent.md) | delete | Deletes a respondent from Drag'n Survey. |
| [Get Respondent Responses](actions/get-respondent-responses.md) | read | Retrieves responses for a Drag'n Survey respondent. |

### Respondent Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Human Readable Respondent Responses](actions/get-human-readable-respondent-responses.md) | read | Retrieves human-readable responses for a Drag'n Survey respondent. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read | Retrieves available surveys from Drag'n Survey. |

### Survey Respondent

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Respondent IDs](actions/list-survey-respondent-ids.md) | read | Retrieves respondent IDs for a Drag'n Survey survey. |
| [List Survey Respondent IDs Paginated](actions/list-survey-respondent-ids-paginated.md) | read | Retrieves paginated respondent IDs for a Drag'n Survey survey. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Drag'n Survey by ID. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhooks from Drag'n Survey. |
| [Subscribe to Webhook](actions/subscribe-to-webhook.md) | create | Creates a webhook subscription in Drag'n Survey. |
| [Unsubscribe from Webhook](actions/unsubscribe-from-webhook.md) | delete | Deletes a webhook from Drag'n Survey. |

