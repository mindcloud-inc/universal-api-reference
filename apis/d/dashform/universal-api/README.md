# <img src="https://images.mindcloud.co/apps/icons/dashform_1774894305072.png" alt="Dashform logo" width="28" height="28"> Dashform: Universal API

Build and manage AI-native forms with Dashform, including authenticated form administration through the Dashform API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dashform/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getaiform.com/
- **Vendor API docs:** https://github.com/makloai/dashform-cli-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashform/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a form in Dashform. |
| [Delete Form](actions/delete-form.md) | delete | Deletes a form from Dashform. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Dashform. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Dashform. |
| [Update Form](actions/update-form.md) | update | Updates a form in Dashform. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Dashform. |

