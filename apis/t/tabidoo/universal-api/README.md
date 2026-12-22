# <img src="https://images.mindcloud.co/apps/icons/tabidoo_1774367948061.png" alt="Tabidoo logo" width="28" height="28"> Tabidoo: Universal API

Tabidoo is a low-code platform for building custom business apps around tables, records, workflows, and templates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tabidoo/latest
- **Category:** IT Operations / Database
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tabidoo.cloud
- **Vendor API docs:** https://tabidoo.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Apps](actions/list-apps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Development App From Production App](actions/create-development-app-from-production-app.md) | create | Creates a development app from a production app in Tabidoo. |
| [Get App](actions/get-app.md) | read | Retrieves an application from a Tabidoo workspace. |
| [List Apps](actions/list-apps.md) | read | Retrieves applications from a Tabidoo workspace. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [List App Tables](actions/list-app-tables.md) | read | Retrieves tables for an application in Tabidoo. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from the Tabidoo marketplace. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from the Tabidoo marketplace. |

