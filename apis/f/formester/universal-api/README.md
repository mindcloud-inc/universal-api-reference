# <img src="https://images.mindcloud.co/apps/icons/formester_1774277989046.png" alt="Formester logo" width="28" height="28"> Formester: Universal API

Create forms, collect responses, and run surveys

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formester/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://formester.com
- **Vendor API docs:** https://docs.formester.com/formester-api-v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formester/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Formester. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Submission](actions/delete-submission.md) | delete | Deletes an existing submission from Formester. |
| [Get Submission](actions/get-submission.md) | read | Retrieves submission details from Formester. |
| [List Submissions](actions/list-submissions.md) | read | Retrieves submissions from Formester. |

