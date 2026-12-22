# <img src="https://images.mindcloud.co/apps/icons/moaform_1774549195891.png" alt="Moaform logo" width="28" height="28"> Moaform: Universal API

Create forms, collect responses, and manage webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moaform/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.moaform.com
- **Vendor API docs:** https://help.moaform.com/hc/en-us/sections/28248280913561-API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moaform/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Submitted Attachment](actions/download-submitted-attachment.md) | read | Retrieves a submitted attachment from Moaform. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a form from your Moaform account. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from your Moaform account. |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Response](actions/delete-response.md) | delete | Deletes a form response from Moaform. |
| [List Form Responses](actions/list-form-responses.md) | read | Retrieves responses for a form in Moaform. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook for a form in Moaform. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from a form in Moaform. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks for a form in Moaform. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a form webhook in Moaform. |

