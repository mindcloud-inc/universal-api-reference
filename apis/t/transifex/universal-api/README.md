# <img src="https://images.mindcloud.co/apps/icons/images-13_1775842345375.png" alt="Transifex logo" width="28" height="28"> Transifex: Universal API

Access Transifex organizations, projects, resources, source strings, and translations through the official REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/transifex/latest
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.transifex.com
- **Vendor API docs:** https://developers.transifex.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transifex/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Delete Project](actions/delete-project.md) | delete |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Language](actions/add-project-language.md) | create |  |
| [Bulk Update Resource Translations](actions/bulk-update-resource-translations.md) | update |  |
| [Create Resource](actions/create-resource.md) | create |  |
| [Create Resource String](actions/create-resource-string.md) | create |  |
| [Create Resource String Comment](actions/create-resource-string-comment.md) | create |  |
| [Delete Project Language Relationship](actions/delete-project-language-relationship.md) | delete |  |
| [Delete Resource](actions/delete-resource.md) | delete |  |
| [Delete Resource String Comment](actions/delete-resource-string-comment.md) | delete |  |
| [Get Language](actions/get-language.md) | read |  |
| [Get Resource](actions/get-resource.md) | read |  |
| [Get Resource String](actions/get-resource-string.md) | read |  |
| [Get Resource String Comment](actions/get-resource-string-comment.md) | read |  |
| [Get Resource Translation](actions/get-resource-translation.md) | read |  |
| [Get Translation Download](actions/get-translation-download.md) | read |  |
| [List Languages](actions/list-languages.md) | read |  |
| [List Project Languages](actions/list-project-languages.md) | read |  |
| [List Resource String Comments](actions/list-resource-string-comments.md) | read |  |
| [List Resource Strings](actions/list-resource-strings.md) | read |  |
| [List Resource Translations](actions/list-resource-translations.md) | read |  |
| [List Resources](actions/list-resources.md) | read |  |
| [Start Translation Download](actions/start-translation-download.md) | create |  |
| [Update Resource](actions/update-resource.md) | update |  |
| [Update Resource String](actions/update-resource-string.md) | update |  |
| [Update Resource String Comment](actions/update-resource-string-comment.md) | update |  |
| [Update Resource Translation](actions/update-resource-translation.md) | update |  |

