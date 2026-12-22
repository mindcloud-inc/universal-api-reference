# <img src="https://images.mindcloud.co/apps/icons/youform_1773441321921.png" alt="Youform logo" width="28" height="28"> Youform: Universal API

Manage Youform forms, submissions, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/youform/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://youform.com
- **Vendor API docs:** https://youform.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youform/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Youform. |
| [List Forms](actions/list-forms.md) | read | Lists forms in Youform. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves your profile from Youform. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Submissions](actions/list-form-submissions.md) | read | Lists submissions for a form in Youform. |
| [Set Submission Refill Link](actions/set-submission-refill-link.md) | update | Enables or disables a submission refill link in Youform. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Youform. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Youform. |

