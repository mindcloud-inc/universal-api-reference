# <img src="https://images.mindcloud.co/apps/icons/question-pro-surveys_1774467904280.png" alt="QuestionPro Surveys logo" width="28" height="28"> QuestionPro Surveys: Universal API

Create, send, and analyze surveys and survey responses

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/questionProSurveys/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.questionpro.com/enterprise-survey-software.html
- **Vendor API docs:** https://www.questionpro.com/api/getting-started.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization](actions/get-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "1234567"
  }
}'
```

## Actions (25)

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Answer](actions/get-answer.md) | read |  |
| [Get Answers](actions/get-answers.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder](actions/get-folder.md) | read |  |
| [Get Folders](actions/get-folders.md) | read |  |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Image](actions/get-image.md) | read |  |
| [Get Images](actions/get-images.md) | read |  |
| [Get User Image](actions/get-user-image.md) | read |  |
| [Get User Images](actions/get-user-images.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Get Question](actions/get-question.md) | read |  |
| [Get Questions](actions/get-questions.md) | read |  |

### Question Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Question Statistics](actions/get-question-statistics.md) | read |  |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder Surveys](actions/get-folder-surveys.md) | read |  |
| [Get Survey](actions/get-survey.md) | read |  |
| [Get User Surveys](actions/get-user-surveys.md) | read |  |

### Survey Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Authentication](actions/get-survey-authentication.md) | read |  |

### Survey Block

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Block](actions/get-survey-block.md) | read |  |
| [Get Survey Blocks](actions/get-survey-blocks.md) | read |  |

### Survey Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response](actions/get-response.md) | read |  |
| [Get Response Filter](actions/get-response-filter.md) | read |  |
| [Get Responses](actions/get-responses.md) | read |  |

### Survey Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Statistics](actions/get-survey-statistics.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Users from Organization](actions/get-all-users-from-organization.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [Search User](actions/search-user.md) | read |  |

