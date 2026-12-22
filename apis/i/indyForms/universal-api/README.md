# <img src="https://images.mindcloud.co/apps/icons/indy-forms_1775661764554.png" alt="IndyForms logo" width="28" height="28"> IndyForms: Universal API

Access IndyForms forms, records, users, and webhooks through the official Public API v2.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/indyForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://indyforms.com/api/
- **Vendor API docs:** https://api.indyforms.com/swagger/index.html?urls.primaryName=Indyforms+Public+Api+v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/indyForms/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read |  |
| [List Forms](actions/list-forms.md) | read |  |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record](actions/get-record.md) | read |  |
| [List Form Records](actions/list-form-records.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

