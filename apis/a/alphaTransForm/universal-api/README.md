# <img src="https://images.mindcloud.co/apps/icons/alpha-trans-form_1782739311699.png" alt="Alpha TransForm logo" width="28" height="28"> Alpha TransForm: Universal API

Manage TransForm forms, submissions, users, and workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/alphaTransForm/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://transform.alphasoftware.com
- **Vendor API docs:** https://documentation.alphasoftware.com/TransFormDocumentation/pages/Ref/API/index.xml

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Status](actions/get-account-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/get-account-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Apikey

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Keys](actions/get-api-keys.md) | read | Retrieves API keys from Alpha TransForm. |
| [Get API Scope Codes](actions/get-api-scope-codes.md) | read | Retrieves API scope codes from Alpha TransForm. |

### Formdefinition

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Commands From Sample JSON](actions/create-form-commands-from-sample-json.md) | read | Retrieves generated form commands from sample JSON in Alpha TransForm. |
| [Create Form Definition](actions/create-form-definition.md) | create | Creates a new form definition in Alpha TransForm. |
| [Delete Form Definition](actions/delete-form-definition.md) | delete | Deletes an existing form definition from Alpha TransForm. |
| [Duplicate Form Definition](actions/duplicate-form-definition.md) | create | Creates a duplicate form definition in Alpha TransForm. |
| [Get Fields In Form](actions/get-fields-in-form.md) | read | Retrieves form fields from Alpha TransForm. |
| [Get Form Definition](actions/get-form-definition.md) | read | Retrieves a form definition from Alpha TransForm. |
| [Get Form Definition Commands](actions/get-form-definition-commands.md) | read | Retrieves form definition commands from Alpha TransForm. |
| [Get Form Media Field Names](actions/get-form-media-field-names.md) | read | Retrieves form media field names from Alpha TransForm. |
| [List Form Definitions](actions/list-form-definitions.md) | read | Retrieves form definitions from Alpha TransForm. |
| [Update Form Definition](actions/update-form-definition.md) | update | Updates an existing form definition in Alpha TransForm. |
| [Update Form Definition Commands](actions/update-form-definition-commands.md) | update | Updates form definition commands in Alpha TransForm. |

### Forminstance

| Action | Operation | Description |
| --- | --- | --- |
| [Change Form Instance Data](actions/change-form-instance-data.md) | update | Updates data for a form instance in Alpha TransForm. |
| [Change Form Instance Metadata](actions/change-form-instance-metadata.md) | update | Updates form instance metadata in Alpha TransForm. |
| [Change Form Instance Status](actions/change-form-instance-status.md) | update | Updates a form instance status in Alpha TransForm. |
| [Create Form Instance](actions/create-form-instance.md) | create | Creates a new form instance in Alpha TransForm. |
| [Delete Form Instance](actions/delete-form-instance.md) | delete | Deletes an existing form instance from Alpha TransForm. |
| [Execute On Submit Events](actions/execute-on-submit-events.md) | update | Executes on-submit events for a form instance in Alpha TransForm. |
| [Get Form Data Array For Form](actions/get-form-data-array-for-form.md) | read | Retrieves form data for all instances of a form in Alpha TransForm. |
| [Get Form Data For Form Instance](actions/get-form-data-for-form-instance.md) | read | Retrieves form data for a form instance in Alpha TransForm. |
| [List Form Instances Across All Forms](actions/list-form-instances-across-all-forms.md) | read | Retrieves form instance data across all forms in Alpha TransForm. |
| [List Form Instances For Form](actions/list-form-instances-for-form.md) | read | Retrieves form instance data for a form in Alpha TransForm. |
| [Render Form As HTML](actions/render-form-as-html.md) | read | Retrieves rendered HTML for form data in Alpha TransForm. |

### Formlookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Lookup List](actions/get-form-lookup-list.md) | read | Retrieves list field choices from Alpha TransForm. |
| [Set Form Lookup List](actions/set-form-lookup-list.md) | update | Updates list field choices in Alpha TransForm. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrations In Account](actions/list-integrations-in-account.md) | read | Retrieves connected applications from Alpha TransForm. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Send Notification To User](actions/send-notification-to-user.md) | create | Sends an email or SMS notification to a user in Alpha TransForm. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Roles In Account](actions/delete-user-roles-in-account.md) | delete | Deletes a user's account roles from Alpha TransForm. |
| [Get Roles In Account](actions/get-roles-in-account.md) | read | Retrieves account roles from Alpha TransForm. |
| [Get User Roles In Account](actions/get-user-roles-in-account.md) | read | Retrieves a user's account roles from Alpha TransForm. |
| [Set User Roles In Account](actions/set-user-roles-in-account.md) | update | Updates a user's account roles in Alpha TransForm. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Account](actions/add-user-to-account.md) | create | Adds a user to an Alpha TransForm account. |
| [Change Form Instance User](actions/change-form-instance-user.md) | update | Updates the user for a form instance in Alpha TransForm. |
| [Change User Display Name](actions/change-user-display-name.md) | update | Updates a user's display name in Alpha TransForm. |
| [Create User Account](actions/create-user-account.md) | create | Creates a new user account in Alpha TransForm. |
| [Invite Users](actions/invite-users.md) | create | Invites users to create Alpha TransForm accounts. |
| [List Users In Account](actions/list-users-in-account.md) | read | Retrieves account users from Alpha TransForm. |
| [Remove User From Account](actions/remove-user-from-account.md) | delete | Removes a user from an Alpha TransForm account. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Status](actions/get-account-status.md) | read | Retrieves account status from Alpha TransForm. |

