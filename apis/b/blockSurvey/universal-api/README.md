# <img src="https://images.mindcloud.co/apps/icons/blocksurvey-icon-square_1775847603196.png" alt="BlockSurvey logo" width="28" height="28"> BlockSurvey: Universal API

BlockSurvey is an end-to-end survey platform for creating secure surveys, managing audience contacts, and configuring response collection rules.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blockSurvey/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://blocksurvey.io
- **Vendor API docs:** https://documents.blocksurvey.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Survey Cut Off Date](actions/get-survey-cut-off-date.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/get-survey-cut-off-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "string"
  }
}'
```

## Actions (12)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in BlockSurvey. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from BlockSurvey. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from BlockSurvey. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in BlockSurvey. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Cut Off Date](actions/get-survey-cut-off-date.md) | read | Retrieves a survey cut off date from BlockSurvey. |
| [Get Survey Limit Maximum Response Count](actions/get-survey-limit-maximum-response-count.md) | read | Retrieves a survey response limit from BlockSurvey. |
| [Get Survey Scheduled Start Date](actions/get-survey-scheduled-start-date.md) | read | Retrieves a survey scheduled start date from BlockSurvey. |
| [Get Survey Text Variable Value](actions/get-survey-text-variable-value.md) | read | Retrieves a survey text variable value from BlockSurvey. |
| [Update Survey Cut Off Date](actions/update-survey-cut-off-date.md) | update | Updates a survey cut off date in BlockSurvey. |
| [Update Survey Limit Maximum Response Count](actions/update-survey-limit-maximum-response-count.md) | update | Updates a survey response limit in BlockSurvey. |
| [Update Survey Scheduled Start Date](actions/update-survey-scheduled-start-date.md) | update | Updates a survey scheduled start date in BlockSurvey. |
| [Update Survey Text Variable Value](actions/update-survey-text-variable-value.md) | update | Updates a survey text variable value in BlockSurvey. |

