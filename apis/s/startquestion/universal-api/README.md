# <img src="https://images.mindcloud.co/apps/icons/images-12_1774630317234.jpeg" alt="Startquestion logo" width="28" height="28"> Startquestion: Universal API

Startquestion is a survey and form platform for creating surveys, forms, tests, and collecting and analyzing responses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/startquestion/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.startquestion.com
- **Vendor API docs:** https://help.startquestion.com/en/collections/3120305-api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Download Result Attachment](actions/download-result-attachment.md) | read | Downloads a survey response attachment from Startquestion. |

### Batch Mailing

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch Mailing](actions/create-batch-mailing.md) | create | Creates a survey mailing from a respondent batch in Startquestion. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Startquestion. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Startquestion. |
| [Search Contacts](actions/search-contacts.md) | read | Searches contacts in Startquestion. |

### Mailing

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailing](actions/create-mailing.md) | create | Creates a survey mailing in Startquestion. |

### Mailing Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Mailing Templates](actions/list-mailing-templates.md) | read | Retrieves mailing templates from Startquestion. |

### Offline Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offline Contact](actions/create-offline-contact.md) | create | Creates a contact in Startquestion for offline distribution. |

### Questions

| Action | Operation | Description |
| --- | --- | --- |
| [List Page Questions](actions/list-page-questions.md) | read | Retrieves questions for a Startquestion survey page. |

### Respondent

| Action | Operation | Description |
| --- | --- | --- |
| [Add Respondent to Survey](actions/add-respondent-to-survey.md) | create | Adds a respondent to a Startquestion survey. |
| [Delete Respondent](actions/delete-respondent.md) | delete | Deletes a respondent from a Startquestion survey. |

### Respondent Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Respondent Batch](actions/create-respondent-batch.md) | create | Creates a respondent batch for a Startquestion survey. |
| [Get Respondent Batch](actions/get-respondent-batch.md) | read | Retrieves a Startquestion respondent batch by ID. |

### Respondent Patch

| Action | Operation | Description |
| --- | --- | --- |
| [Append Respondent Batch](actions/append-respondent-batch.md) | create | Adds respondents to a Startquestion batch. |
| [Get Respondent Patch](actions/get-respondent-patch.md) | read | Retrieves a Startquestion respondent patch by ID. |

### Respondents

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Respondents](actions/list-survey-respondents.md) | read | Retrieves respondents for a Startquestion survey. |
| [Search Survey Respondents](actions/search-survey-respondents.md) | read | Searches respondents in a Startquestion survey. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response V2 by ID](actions/get-response-v2-by-id.md) | read | Retrieves a survey response from Startquestion by response ID with the v2 results format. |
| [Get Response V2 by Token](actions/get-response-v2-by-token.md) | read | Retrieves a survey response from Startquestion by token with the v2 results format. |
| [Get Response V3 by ID](actions/get-response-v3-by-id.md) | read | Retrieves a survey response from Startquestion by response ID with the v3 results format. |
| [Get Response V3 by Token](actions/get-response-v3-by-token.md) | read | Retrieves a survey response from Startquestion by token with the v3 results format. |

### Responses

| Action | Operation | Description |
| --- | --- | --- |
| [List Responses V2](actions/list-responses-v2.md) | read | Retrieves survey responses from Startquestion with the v2 results format. |
| [List Responses V3](actions/list-responses-v3.md) | read | Retrieves survey responses from Startquestion with the v3 results format. |
| [Search Responses by External Key](actions/search-responses-by-external-key.md) | read | Retrieves survey responses from Startquestion by external key. |

### Result Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Result Metadata by Response ID](actions/get-result-metadata-by-response-id.md) | read | Retrieves survey results metadata from Startquestion by response ID. |
| [Get Result Metadata by Token](actions/get-result-metadata-by-token.md) | read | Retrieves survey results metadata from Startquestion by token. |
| [Get Results Metadata](actions/get-results-metadata.md) | read | Retrieves survey results metadata from Startquestion. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey](actions/get-survey.md) | read | Retrieves a survey from Startquestion by ID. |

### Surveys

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from Startquestion. |
| [Search Surveys](actions/search-surveys.md) | read | Searches surveys in Startquestion. |

