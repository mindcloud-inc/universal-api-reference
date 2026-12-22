# <img src="https://images.mindcloud.co/apps/icons/images_1773958814679.jpeg" alt="Hireflix logo" width="28" height="28"> Hireflix: Universal API

Invite candidates, review interviews, and manage hiring workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hireflix/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hireflix.com
- **Vendor API docs:** https://api.hireflix.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Positions](actions/list-positions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-positions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from Hireflix. |

### Interview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interview](actions/get-interview.md) | read | Retrieves an interview from Hireflix. |

### Interview Archive

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Interview](actions/archive-interview.md) | update | Archives or restores an interview in Hireflix. |

### Interview Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interview Candidate](actions/get-interview-candidate.md) | read | Retrieves candidate details for an interview in Hireflix. |

### Interview Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Interview Comment](actions/add-interview-comment.md) | create | Creates an interview comment in Hireflix. |
| [List Interview Comments](actions/list-interview-comments.md) | read | Retrieves comments for an interview in Hireflix. |

### Interview External Id

| Action | Operation | Description |
| --- | --- | --- |
| [Set Interview External ID](actions/set-interview-external-id.md) | update | Updates an interview external ID in Hireflix. |

### Interview Finalist

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Interview Finalist](actions/mark-interview-finalist.md) | update | Updates finalist status for an interview in Hireflix. |

### Interview Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Candidate To Interview](actions/invite-candidate-to-interview.md) | create | Invites a candidate to an interview in Hireflix. |

### Interview Score

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interview Scores](actions/get-interview-scores.md) | read | Retrieves scoring details for an interview in Hireflix. |
| [Score Interview](actions/score-interview.md) | update | Updates an interview score in Hireflix. |

### Interview Share Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Interview Share Link](actions/create-interview-share-link.md) | create | Creates a shareable interview link in Hireflix. |
| [Remove Interview Share Link](actions/remove-interview-share-link.md) | delete | Deletes a shareable interview link from Hireflix. |

### Interview Step

| Action | Operation | Description |
| --- | --- | --- |
| [List Interview Steps](actions/list-interview-steps.md) | read | Retrieves steps for an interview in Hireflix. |

### Interview Thumbnail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interview Thumbnails](actions/get-interview-thumbnails.md) | read | Retrieves thumbnail images for an interview in Hireflix. |

### Interview Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interview Tracking](actions/get-interview-tracking.md) | read | Retrieves tracking events for an interview in Hireflix. |

### Interview User Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interview User Metadata](actions/get-interview-user-metadata.md) | read | Retrieves user metadata for an interview in Hireflix. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Permissions](actions/get-permissions.md) | read | Retrieves account permissions from Hireflix. |

### Position

| Action | Operation | Description |
| --- | --- | --- |
| [Get Position](actions/get-position.md) | read | Retrieves a position from Hireflix. |
| [List Positions](actions/list-positions.md) | read | Retrieves positions from Hireflix. |

### Position Interview List

| Action | Operation | Description |
| --- | --- | --- |
| [List Position Interviews](actions/list-position-interviews.md) | read | Retrieves interviews for a position in Hireflix. |

### Position Interview Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Position Interview Stats](actions/get-position-interview-stats.md) | read | Retrieves interview stats for a position in Hireflix. |

### Position Public Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Position Public Submission Settings](actions/get-position-public-submission-settings.md) | read | Retrieves public submission settings for a position in Hireflix. |

### Position Question

| Action | Operation | Description |
| --- | --- | --- |
| [List Position Questions](actions/list-position-questions.md) | read | Retrieves interview questions for a position in Hireflix. |

### Position Shareable Link

| Action | Operation | Description |
| --- | --- | --- |
| [List Position Shareable Links](actions/list-position-shareable-links.md) | read | Retrieves shareable links for a position in Hireflix. |

### Position Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Position Tags](actions/list-position-tags.md) | read | Retrieves available position tags from Hireflix. |
| [List Tags for Position](actions/list-tags-for-position.md) | read | Retrieves tags assigned to a position in Hireflix. |

### Position User

| Action | Operation | Description |
| --- | --- | --- |
| [List Position Users](actions/list-position-users.md) | read | Retrieves users assigned to a position in Hireflix. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template by type from Hireflix. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates by type from Hireflix. |

### Theme

| Action | Operation | Description |
| --- | --- | --- |
| [Get Theme](actions/get-theme.md) | read | Retrieves a theme from Hireflix. |
| [List Themes](actions/list-themes.md) | read | Retrieves themes from Hireflix. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves account usage metrics from Hireflix. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Info](actions/get-current-user-info.md) | read | Retrieves current user info from Hireflix. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Hireflix. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Hireflix. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Hireflix. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Hireflix. |

### Webhook Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Logs](actions/list-webhook-logs.md) | read | Retrieves webhook logs from Hireflix. |

### Webhook Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Secret Key](actions/get-webhook-secret-key.md) | read | Retrieves the webhook secret key from Hireflix. |

