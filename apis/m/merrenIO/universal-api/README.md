# <img src="https://images.mindcloud.co/apps/icons/id-vve-bjs8m-1775587781298_1775587786575.jpeg" alt="MerrenIO logo" width="28" height="28"> MerrenIO: Universal API

Merren is an AI-powered customer research platform that supports customer feedback survey integrations through APIs, webhooks, and connected applications.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/merrenIO/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://merren.io
- **Vendor API docs:** https://merren.io/api-integration/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Filter Compare And Export Responses](actions/filter-compare-and-export-responses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/filter-compare-and-export-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "question",
    "surveyId": "680000000000000000000000"
  }
}'
```

## Actions (38)

### Carry Forward Question

| Action | Operation | Description |
| --- | --- | --- |
| [Carry Forward Selected Answers](actions/carry-forward-selected-answers.md) | update |  |

### Facebook Messenger Deploy Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Facebook Messenger Deploy Link](actions/generate-facebook-messenger-deploy-link.md) | create |  |

### Filtered Response Report

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Compare And Export Responses](actions/filter-compare-and-export-responses.md) | read |  |

### Forced Carry Forward Question

| Action | Operation | Description |
| --- | --- | --- |
| [Force Carry Forward Last Option](actions/force-carry-forward-last-option.md) | update |  |

### Insight Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Insight Data](actions/get-insight-data.md) | read |  |

### Multi Choice Question

| Action | Operation | Description |
| --- | --- | --- |
| [Configure Multi Choice Nominal Question](actions/configure-multi-choice-nominal-question.md) | update |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Section](actions/add-section.md) | create |  |
| [Add Survey Language Set](actions/add-survey-language-set.md) | update |  |
| [Build Question And Media Prompt Flow](actions/build-question-and-media-prompt-flow.md) | create |  |
| [Change Survey Category](actions/change-survey-category.md) | update |  |
| [Clone Survey](actions/clone-survey.md) | create |  |
| [Configure Repeat Response Rule](actions/configure-repeat-response-rule.md) | update |  |
| [Create Date Question](actions/create-date-question.md) | create |  |
| [Create Media Message](actions/create-media-message.md) | create |  |
| [Create Media Response Question](actions/create-media-response-question.md) | create |  |
| [Create Nominal Question](actions/create-nominal-question.md) | create |  |
| [Create Numeric Question](actions/create-numeric-question.md) | create |  |
| [Create PII Email Question](actions/create-pii-email-question.md) | create |  |
| [Create PII Telephone Question](actions/create-pii-telephone-question.md) | create |  |
| [Create Ranking Question](actions/create-ranking-question.md) | create |  |
| [Create Scale Question](actions/create-scale-question.md) | create |  |
| [Create Survey From Scratch](actions/create-survey-from-scratch.md) | create |  |
| [Create Survey From Template](actions/create-survey-from-template.md) | create |  |
| [Create Survey With AI Builder](actions/create-survey-with-ai-builder.md) | create |  |
| [Create Text Message](actions/create-text-message.md) | create |  |
| [Create Text Question](actions/create-text-question.md) | create |  |
| [Preview Survey Flow](actions/preview-survey-flow.md) | read |  |
| [Rename Survey](actions/rename-survey.md) | update |  |

### Panel Respondent Source

| Action | Operation | Description |
| --- | --- | --- |
| [Use Merren Panel To Source Respondents](actions/use-merren-panel-to-source-respondents.md) | create |  |

### Randomized Question

| Action | Operation | Description |
| --- | --- | --- |
| [Randomize Multiple Choice Options](actions/randomize-multiple-choice-options.md) | update |  |

### Response Summary Report

| Action | Operation | Description |
| --- | --- | --- |
| [View Individual Table And Pie Chart Responses](actions/view-individual-table-and-pie-chart-responses.md) | read |  |

### Single Choice Question

| Action | Operation | Description |
| --- | --- | --- |
| [Configure Single Choice Nominal Question](actions/configure-single-choice-nominal-question.md) | update |  |

### Survey Language Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Prompt Respondent To Choose Language](actions/prompt-respondent-to-choose-language.md) | update |  |

### Translated Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Auto Translate Multilingual Survey](actions/auto-translate-multilingual-survey.md) | update |  |

### Translation Update

| Action | Operation | Description |
| --- | --- | --- |
| [Manually Edit Translations](actions/manually-edit-translations.md) | update |  |

### Whatsapp Deploy Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate WhatsApp Deploy Link](actions/generate-whats-app-deploy-link.md) | create |  |

### Whatsapp Push Csv Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload CSV For WhatsApp Push](actions/upload-csv-for-whats-app-push.md) | create |  |

### Whatsapp Push Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Send WhatsApp Push Invitations](actions/send-whats-app-push-invitations.md) | create |  |

