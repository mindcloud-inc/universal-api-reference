# <img src="https://images.mindcloud.co/apps/icons/documint_1773852324047.png" alt="Documint logo" width="28" height="28"> Documint: Universal API

Generate documents from Documint templates, list and manage templates, and merge data into downloadable documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/documint/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://documint.me/
- **Vendor API docs:** https://documenter.getpostman.com/view/11741160/TVK5cLxQ

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documint/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (5)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Merge Template](actions/merge-template.md) | create | Creates a document from a template in Documint. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Template](actions/delete-template.md) | delete | Permanently deletes an existing template from Documint. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Documint by ID. |
| [List Templates](actions/list-templates.md) | read | Retrieves a list of templates from Documint. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Documint. |

