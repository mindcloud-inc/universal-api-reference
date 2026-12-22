# <img src="https://images.mindcloud.co/apps/icons/67e406af05acd6cbb067951f-weavely-fav-32_1775674651754.png" alt="Weavely logo" width="28" height="28"> Weavely: Universal API

Generate AI-powered forms, collect responses, and sync data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weavely/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.weavely.ai/
- **Vendor API docs:** https://help.weavely.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weavely/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in Weavely. |
| [Generate Form](actions/generate-form.md) | create | Creates a generated form in Weavely from a prompt. |
| [Get Form Fields](actions/get-form-fields.md) | read | Retrieves fields from a Weavely form. |
| [Get Published Form Specification](actions/get-published-form-specification.md) | read | Retrieves a published form specification from Weavely. |
| [List Team Forms](actions/list-team-forms.md) | read | Retrieves forms from a Weavely team. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in Weavely. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Weavely. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook for a Weavely form. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from a Weavely form. |

