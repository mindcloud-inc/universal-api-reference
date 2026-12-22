# <img src="https://images.mindcloud.co/apps/icons/form-robin_1774635898206.png" alt="FormRobin logo" width="28" height="28"> FormRobin: Universal API

Manage forms, folders, and form submissions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formRobin/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://formrobin.com
- **Vendor API docs:** https://formrobin.com/developer/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formRobin/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Sessions](actions/list-form-sessions.md) | read | Retrieves form sessions for a specific form in FormRobin. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in FormRobin. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from FormRobin. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from FormRobin. |
| [List Forms](actions/list-forms.md) | read | Retrieves a list of forms from FormRobin. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in FormRobin. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from FormRobin. |

