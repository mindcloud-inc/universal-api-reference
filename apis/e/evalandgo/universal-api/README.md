# <img src="https://images.mindcloud.co/apps/icons/idj-qzmq4e-b-1774468515981_1774468528191.jpeg" alt="Evalandgo logo" width="28" height="28"> Evalandgo: Universal API

Create surveys, collect responses, and analyze questionnaire results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/evalandgo/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.evalandgo.com
- **Vendor API docs:** https://app.evalandgo.com/api/docs/v3

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Groups](actions/list-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Evalandgo. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Evalandgo. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from Evalandgo. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from Evalandgo. |

### Form Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Response](actions/create-form-response.md) | create | Creates a form response in Evalandgo. |
| [Retrieve Form Response](actions/retrieve-form-response.md) | read | Retrieves a form response from Evalandgo. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Form Question](actions/retrieve-form-question.md) | read | Retrieves a form question from Evalandgo. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Evalandgo. |
| [Retrieve Group](actions/retrieve-group.md) | read | Retrieves a group from Evalandgo. |

### Multiple Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Multiple Response](actions/create-multiple-response.md) | create | Creates a multiple response in Evalandgo. |
| [Update Multiple Response](actions/update-multiple-response.md) | update | Updates an existing multiple response in Evalandgo. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Questionnaire Questions](actions/list-questionnaire-questions.md) | read | Retrieves questions for a questionnaire from Evalandgo. |

### Question Drawing File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Question Drawing Files](actions/download-question-drawing-files.md) | read | Retrieves drawing files for a question from Evalandgo. |

### Question Upload File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Question Upload Files](actions/download-question-upload-files.md) | read | Retrieves uploaded files for a question from Evalandgo. |

### Questionnaire

| Action | Operation | Description |
| --- | --- | --- |
| [List Questionnaires](actions/list-questionnaires.md) | read | Retrieves questionnaires from Evalandgo. |
| [Retrieve Questionnaire](actions/retrieve-questionnaire.md) | read | Retrieves a questionnaire from Evalandgo. |

### Respondent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Respondent](actions/create-respondent.md) | create | Creates a new respondent in Evalandgo. |
| [List Contact Respondents](actions/list-contact-respondents.md) | read | Retrieves respondents for a contact from Evalandgo. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Question Responses](actions/list-question-responses.md) | read | Retrieves responses for a question from Evalandgo. |
| [List Respondent Responses](actions/list-respondent-responses.md) | read | Retrieves responses for a respondent from Evalandgo. |
| [Retrieve Respondent Response](actions/retrieve-respondent-response.md) | read | Retrieves a response for a respondent from Evalandgo. |

### Response Input

| Action | Operation | Description |
| --- | --- | --- |
| [Update Form Response Input](actions/update-form-response-input.md) | update | Updates an input in a form response in Evalandgo. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Evalandgo. |

### Text Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text Response](actions/create-text-response.md) | create | Creates a text response in Evalandgo. |
| [Update Text Response](actions/update-text-response.md) | update | Updates an existing text response in Evalandgo. |

### Unique Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Unique Response](actions/create-unique-response.md) | create | Creates a unique response in Evalandgo. |
| [Update Unique Response](actions/update-unique-response.md) | update | Updates an existing unique response in Evalandgo. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Evalandgo. |
| [List Questionnaire Webhooks](actions/list-questionnaire-webhooks.md) | read | Retrieves webhooks for a questionnaire from Evalandgo. |
| [Replace Webhook](actions/replace-webhook.md) | update | Updates an existing webhook in Evalandgo. |

