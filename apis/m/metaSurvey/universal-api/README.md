# <img src="https://images.mindcloud.co/apps/icons/e-wcj8gwent-ccoyzo-exe-qdclhf4_1776820853425.png" alt="MetaSurvey logo" width="28" height="28"> MetaSurvey: Universal API

Create interactive card-style surveys for feedback collection and lead generation, with embeds, automations, and response tracking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/metaSurvey/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getmetasurvey.com/
- **Vendor API docs:** https://getmetasurvey.com/help

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metaSurvey/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder.md) | delete |  |
| [Get Folder](actions/get-folder.md) | read |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Update Folder](actions/update-folder.md) | update |  |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Responses](actions/list-survey-responses.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey](actions/create-survey.md) | create |  |
| [Delete Survey](actions/delete-survey.md) | delete |  |
| [Duplicate Survey](actions/duplicate-survey.md) | create |  |
| [Get Survey](actions/get-survey.md) | read |  |
| [Publish Survey](actions/publish-survey.md) | update |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Question Choice](actions/create-question-choice.md) | create |  |
| [Create Survey Question](actions/create-survey-question.md) | create |  |
| [Delete Question Choice](actions/delete-question-choice.md) | delete |  |
| [Delete Survey Question](actions/delete-survey-question.md) | delete |  |
| [Duplicate Survey Question](actions/duplicate-survey-question.md) | create |  |
| [List Survey Questions](actions/list-survey-questions.md) | read |  |
| [Update Question Choice](actions/update-question-choice.md) | update |  |
| [Update Survey Question](actions/update-survey-question.md) | update |  |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read |  |

