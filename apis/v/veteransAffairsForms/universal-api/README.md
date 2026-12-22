# <img src="https://images.mindcloud.co/apps/icons/seal-of-the-u_1777930131103.png" alt="Veterans Affairs Forms logo" width="28" height="28"> Veterans Affairs Forms: Universal API

Look up VA forms, search form metadata, retrieve PDF links, and check revision history from the Department of Veterans Affairs VA Forms API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/veteransAffairsForms/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.va.gov/explore/api/va-forms
- **Vendor API docs:** https://developer.va.gov/explore/api/va-forms/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List VA Forms](actions/list-va-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veteransAffairsForms/actions/list-va-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Va Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get VA Form](actions/get-va-form.md) | read | Retrieves a VA form by form name. |
| [List VA Forms](actions/list-va-forms.md) | read | Finds VA forms by number, keyword, or title. |

