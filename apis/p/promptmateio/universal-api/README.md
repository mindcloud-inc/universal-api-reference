# <img src="https://images.mindcloud.co/apps/icons/promptmateio_1774987923406.png" alt="Promptmate.io logo" width="28" height="28"> Promptmate.io: Universal API

Promptmate.io API for templates, apps, app jobs, projects, webhooks, reference data, and user info.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/promptmateio/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://promptmate.io
- **Vendor API docs:** https://apidoc.promptmate.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get App Result Rows](actions/get-app-result-rows.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptmateio/actions/get-app-result-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

## Actions (12)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [List Apps](actions/list-apps.md) | read |  |
| [Use Template](actions/use-template.md) | create |  |

### App Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create App Job](actions/create-app-job.md) | create |  |

### App Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Result Rows](actions/get-app-result-rows.md) | read |  |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read |  |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

