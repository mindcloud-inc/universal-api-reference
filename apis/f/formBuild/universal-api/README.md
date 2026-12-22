# <img src="https://images.mindcloud.co/apps/icons/form-build_1773349029429.png" alt="123FormBuild logo" width="28" height="28"> 123FormBuild: Universal API

Build forms, collect data, and automate workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formBuild/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.123formbuilder.com/
- **Vendor API docs:** https://www.123formbuilder.com/developer/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formBuild/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Fields](actions/list-form-fields.md) | read | Retrieves form fields from a form in 123FormBuilder. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in 123FormBuilder. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from 123FormBuilder. |
| [Delete Multiple Forms](actions/delete-multiple-forms.md) | delete | Deletes multiple forms from your 123FormBuilder account. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from 123FormBuilder. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from your 123FormBuilder account. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in 123FormBuilder. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Submission](actions/delete-submission.md) | delete | Deletes an existing submission from a 123FormBuilder form. |
| [Get Submission](actions/get-submission.md) | read | Retrieves a submission from a form in 123FormBuilder. |
| [List Submissions](actions/list-submissions.md) | read | Retrieves submissions from a form in 123FormBuilder. |
| [Update Submission](actions/update-submission.md) | update | Updates an existing submission in a 123FormBuilder form. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Forms](actions/list-group-forms.md) | read | Retrieves forms from a group in 123FormBuilder. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in 123FormBuilder. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from 123FormBuilder. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from your 123FormBuilder account. |
| [Share Group](actions/share-group.md) | update | Shares a group in 123FormBuilder with a user. |
| [Unshare Group](actions/unshare-group.md) | update | Removes a user's access to a group in 123FormBuilder. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in 123FormBuilder. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in 123FormBuilder when available for your account. |
| [Create Subuser](actions/create-subuser.md) | create | Creates a new subuser in 123FormBuilder. |
| [List Users](actions/list-users.md) | read | Retrieves the master user and subusers from 123FormBuilder. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in 123FormBuilder. |
| [Update User](actions/update-user.md) | update | Updates an existing user in 123FormBuilder. |

