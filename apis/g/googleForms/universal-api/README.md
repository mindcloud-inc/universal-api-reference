# <img src="https://images.mindcloud.co/apps/icons/google-forms-default_1779719542830.png" alt="Google Forms logo" width="28" height="28"> Google Forms: Universal API

Create forms, collect responses, share surveys, and analyze results.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docs.google.com/forms/
- **Vendor API docs:** https://developers.google.com/workspace/forms/api/reference/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Form](actions/get-form.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/get-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "1FAIpQLSdExampleFormId"
  }
}'
```

## Actions (31)

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Add Questions To Form](actions/add-questions-to-form.md) | update | Adds multiple questions to a form in Google Forms. |
| [Batch Update Form](actions/batch-update-form.md) | update | Applies batch updates to a form in Google Forms. |
| [Create Choice Question](actions/create-choice-question.md) | update | Creates a choice question in Google Forms. |
| [Create Date Question](actions/create-date-question.md) | update | Creates a date question in Google Forms. |
| [Create Form](actions/create-form.md) | create | Creates a new empty form in Google Forms. |
| [Create Form Watch](actions/create-form-watch.md) | create | Creates a new seven-day form watch in Google Forms. |
| [Create Image Item](actions/create-image-item.md) | update | Creates an image item in Google Forms. |
| [Create Question Group Item](actions/create-question-group-item.md) | update | Creates a question group item in Google Forms. |
| [Create Question Item](actions/create-question-item.md) | update | Creates a question item in Google Forms. |
| [Create Rating Question](actions/create-rating-question.md) | update | Creates a rating question in Google Forms. |
| [Create Scale Question](actions/create-scale-question.md) | update | Creates a scale question in Google Forms. |
| [Create Section Header Item](actions/create-section-header-item.md) | update | Creates a section header item in Google Forms. |
| [Create Text Item](actions/create-text-item.md) | update | Creates a static text item in Google Forms. |
| [Create Text Question](actions/create-text-question.md) | update | Creates a text question in Google Forms. |
| [Create Time Question](actions/create-time-question.md) | update | Creates a time question in Google Forms. |
| [Create Video Item](actions/create-video-item.md) | update | Creates a video item in Google Forms. |
| [Delete Form Item](actions/delete-form-item.md) | update | Deletes an existing form item from Google Forms. |
| [Delete Form Watch](actions/delete-form-watch.md) | delete | Deletes an existing form watch from Google Forms. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Google Forms. |
| [Get Form Response](actions/get-form-response.md) | read | Retrieves a form response from Google Forms. |
| [List Form Responses](actions/list-form-responses.md) | read | Retrieves form responses from Google Forms. |
| [List Form Watches](actions/list-form-watches.md) | read | Retrieves form watches from Google Forms. |
| [Move Form Item](actions/move-form-item.md) | update | Moves a form item within Google Forms. |
| [Move Question To Section](actions/move-question-to-section.md) | update | Moves a question into a section in Google Forms. |
| [Renew Form Watch](actions/renew-form-watch.md) | update | Renews a form watch in Google Forms for seven days. |
| [Set Collect Email](actions/set-collect-email.md) | update | Updates a form's email collection settings in Google Forms. |
| [Set Publish Settings](actions/set-publish-settings.md) | update | Updates a form's publish settings in Google Forms. |
| [Set Quiz Mode](actions/set-quiz-mode.md) | update | Updates a form's quiz mode in Google Forms. |
| [Update Form Info](actions/update-form-info.md) | update | Updates a form's title or description in Google Forms. |
| [Update Form Item](actions/update-form-item.md) | update | Updates an existing form item in Google Forms. |
| [Update Form Settings](actions/update-form-settings.md) | update | Updates a form's settings in Google Forms. |

