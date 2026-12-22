# <img src="https://images.mindcloud.co/apps/icons/forminit_1773751273410.png" alt="Forminit logo" width="28" height="28"> Forminit: Universal API

Submit forms and manage form submissions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/forminit/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://forminit.com
- **Vendor API docs:** https://forminit.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Submissions](actions/list-submissions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forminit/actions/list-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (2)

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Submissions](actions/list-submissions.md) | read | Retrieves submissions for a specific Forminit form. |
| [Submit Form](actions/submit-form.md) | create | Creates a new submission for a Forminit form. |

