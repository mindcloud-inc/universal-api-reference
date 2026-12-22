# <img src="https://images.mindcloud.co/apps/icons/smart-survey_1774377279356.png" alt="SmartSurvey logo" width="28" height="28"> SmartSurvey: Universal API

SmartSurvey API provides access to survey data, from listing all surveys to getting all the responses for a survey.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartSurvey/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smartsurvey.co.uk
- **Vendor API docs:** https://docs.smartsurvey.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Close Survey](actions/close-survey.md) | update | Closes a survey and its tracking links in SmartSurvey. |
| [Copy Survey](actions/copy-survey.md) | create | Copies an existing survey in SmartSurvey. |
| [Create Survey](actions/create-survey.md) | create | Creates a new survey in SmartSurvey. |
| [Delete Survey](actions/delete-survey.md) | delete | Deletes an existing survey from SmartSurvey. |
| [Get Survey](actions/get-survey.md) | read | Retrieves a survey from your SmartSurvey account. |
| [Get Survey Details](actions/get-survey-details.md) | read | Retrieves detailed survey information from SmartSurvey. |
| [List Surveys](actions/list-surveys.md) | read | Retrieves all surveys in your SmartSurvey account. |
| [Open Survey](actions/open-survey.md) | update | Opens a survey's default tracking link in SmartSurvey. |
| [Print Survey](actions/print-survey.md) | read | Renders a SmartSurvey survey as HTML, Word, or PDF. |
| [Update Survey Result Sharing](actions/update-survey-result-sharing.md) | update | Updates result sharing settings for a SmartSurvey survey. |

### Survey Export

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Survey Export](actions/delete-survey-export.md) | delete | Deletes an existing survey export from SmartSurvey. |
| [Download Latest Survey Export](actions/download-latest-survey-export.md) | read | Downloads the latest survey export file from SmartSurvey. |
| [Download Latest Survey Export By Type](actions/download-latest-survey-export-by-type.md) | read | Downloads the latest survey export file by type from SmartSurvey. |
| [Download Survey Export](actions/download-survey-export.md) | read | Downloads a survey export file from SmartSurvey. |
| [Get Survey Export](actions/get-survey-export.md) | read | Retrieves a survey export from SmartSurvey. |
| [List Survey Exports](actions/list-survey-exports.md) | read | Retrieves all survey exports for a SmartSurvey survey. |
| [Replace Survey Export Emails](actions/replace-survey-export-emails.md) | update | Replaces email addresses in future scheduled survey exports in SmartSurvey. |

### Survey Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey Folder](actions/create-survey-folder.md) | create | Creates a new survey folder in SmartSurvey. |
| [Get Survey Folder](actions/get-survey-folder.md) | read | Retrieves a survey folder from SmartSurvey. |
| [Get Survey Folder Details](actions/get-survey-folder-details.md) | read | Retrieves a survey folder with its surveys from SmartSurvey. |
| [List Survey Folders](actions/list-survey-folders.md) | read | Retrieves all survey folders from SmartSurvey. |

### Survey Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Invitation](actions/get-survey-invitation.md) | read | Retrieves a survey invitation from SmartSurvey. |
| [List Survey Invitations](actions/list-survey-invitations.md) | read | Retrieves survey invitations for a SmartSurvey survey. |
| [Send Survey Invitation](actions/send-survey-invitation.md) | create | Sends a SmartSurvey invitation to one recipient. |
| [Send Survey Invitation Batch](actions/send-survey-invitation-batch.md) | create | Sends a SmartSurvey invitation to multiple recipients. |

### Survey Invitation Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Invitation Fields](actions/get-survey-invitation-fields.md) | read | Retrieves custom fields for a SmartSurvey invitation. |

### Survey Invitation Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Invitation Responses](actions/list-survey-invitation-responses.md) | read | Retrieves responses for a SmartSurvey invitation. |

### Survey Owner

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Owner Information](actions/get-survey-owner-information.md) | read | Retrieves survey owner information and metadata from SmartSurvey. |

### Survey Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Response](actions/get-survey-response.md) | read | Retrieves a survey response from SmartSurvey. |
| [List Survey Responses](actions/list-survey-responses.md) | read | Retrieves survey responses from a SmartSurvey survey. |

### Survey Tracking Link

| Action | Operation | Description |
| --- | --- | --- |
| [Close Survey Tracking Link](actions/close-survey-tracking-link.md) | update | Closes a survey tracking link in SmartSurvey. |
| [Copy Survey Tracking Link](actions/copy-survey-tracking-link.md) | create | Copies an existing survey tracking link in SmartSurvey. |
| [Create Survey Tracking Link](actions/create-survey-tracking-link.md) | create | Creates a new survey tracking link in SmartSurvey. |
| [Delete Survey Tracking Link](actions/delete-survey-tracking-link.md) | delete | Deletes an existing survey tracking link from SmartSurvey. |
| [Get Survey Tracking Link](actions/get-survey-tracking-link.md) | read | Retrieves a survey tracking link from SmartSurvey. |
| [List Survey Tracking Links](actions/list-survey-tracking-links.md) | read | Retrieves tracking links for a SmartSurvey survey. |
| [Open Survey Tracking Link](actions/open-survey-tracking-link.md) | update | Opens a survey tracking link in SmartSurvey. |
| [Update Survey Tracking Link](actions/update-survey-tracking-link.md) | update | Updates an existing survey tracking link in SmartSurvey. |
| [Update Survey Tracking Link Auto Close Date](actions/update-survey-tracking-link-auto-close-date.md) | update | Updates a survey tracking link auto-close date in SmartSurvey. |
| [Update Survey Tracking Link Text](actions/update-survey-tracking-link-text.md) | update | Updates the text of a survey tracking link in SmartSurvey. |

