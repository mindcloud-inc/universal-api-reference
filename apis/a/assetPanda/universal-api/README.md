# <img src="https://images.mindcloud.co/apps/icons/images-4_1774625858641.png" alt="Asset Panda logo" width="28" height="28"> Asset Panda: Universal API

Track assets, manage inventory, and organize records and reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/assetPanda/latest
- **Category:** Support / Field Service
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.assetpanda.com
- **Vendor API docs:** https://team-asset-panda.readme.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Self Details](actions/retrieve-self-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assetPanda/actions/retrieve-self-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account User](actions/create-account-user.md) | create | Creates a new user account in Asset Panda. |
| [Delete Account](actions/delete-account.md) | delete | Deletes an account from Asset Panda. |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from Asset Panda. |

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action](actions/get-action.md) | read | Retrieves an action from Asset Panda. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from Asset Panda. |

### Action Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Multiple Action Fields](actions/create-multiple-action-fields.md) | create | Creates multiple action fields in Asset Panda. |
| [Delete Action Field](actions/delete-action-field.md) | delete | Deletes an action field from Asset Panda. |
| [List Action Fields](actions/list-action-fields.md) | read | Retrieves action fields from Asset Panda. |
| [Update Action Field](actions/update-action-field.md) | update | Updates an action field in Asset Panda. |

### Action Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Group](actions/get-action-group.md) | read | Retrieves an action group from Asset Panda. |

### Action Object

| Action | Operation | Description |
| --- | --- | --- |
| [Create Multiple](actions/create-multiple.md) | create | Creates multiple action objects in Asset Panda. |
| [List Action Objects](actions/list-action-objects.md) | read | Retrieves action objects from Asset Panda. |
| [List Returnable Action Objects](actions/list-returnable-action-objects.md) | read | Retrieves returnable action objects from Asset Panda. |
| [Return Multiple](actions/return-multiple.md) | read | Returns multiple objects in Asset Panda. |
| [Return Object](actions/return-object.md) | read | Returns an object in Asset Panda. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attachment](actions/delete-attachment.md) | delete | Deletes an attachment from Asset Panda. |
| [Link Attachment to Object](actions/link-attachment-to-object.md) | update | Links an attachment to an object in Asset Panda. |
| [List Attachments](actions/list-attachments.md) | read | Retrieves attachments from Asset Panda. |
| [Update Attachment](actions/update-attachment.md) | update | Updates an attachment in Asset Panda. |

### Attachment Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new attachment folder in Asset Panda. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an attachment folder from Asset Panda. |

### Change Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Change Logs](actions/list-change-logs.md) | read | Retrieves change logs from Asset Panda. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Asset Panda. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Asset Panda. |

### Group Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group Action](actions/create-group-action.md) | create | Creates a new group action in Asset Panda. |
| [List Group Actions](actions/list-group-actions.md) | read | Retrieves group actions from Asset Panda. |

### Group Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Action Fields](actions/list-group-action-fields.md) | read | Retrieves group action fields from Asset Panda. |
| [List Group Fields](actions/list-group-fields.md) | read | Retrieves group fields from Asset Panda. |

### Group Object

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Objects](actions/archive-objects.md) | update | Archives objects in Asset Panda. |
| [Attach Attachment to Object](actions/attach-attachment-to-object.md) | update | Attaches an attachment to an object in Asset Panda. |
| [Create Object](actions/create-object.md) | create | Creates one or more objects in Asset Panda. |
| [Detach Attachment from Object](actions/detach-attachment-from-object.md) | update | Detaches an attachment from an object in Asset Panda. |
| [Search Objects](actions/search-objects.md) | read | Finds objects in Asset Panda. |
| [Unarchive Objects](actions/unarchive-objects.md) | update | Unarchives objects in Asset Panda. |
| [Update Group Object](actions/update-group-object.md) | update | Updates a group object in Asset Panda. |
| [Update Multiple Objects](actions/update-multiple-objects.md) | update | Updates multiple objects in Asset Panda. |

### Group Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Statuses](actions/list-group-statuses.md) | read | Retrieves group statuses from Asset Panda. |

### Linked Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Linked Fields](actions/list-linked-fields.md) | read | Retrieves linked fields from Asset Panda. |

### Linked Object

| Action | Operation | Description |
| --- | --- | --- |
| [List Linked Objects](actions/list-linked-objects.md) | read | Retrieves linked objects from Asset Panda. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Create Report](actions/create-report.md) | create | Creates a new report in Asset Panda. |
| [Delete Report](actions/delete-report.md) | delete | Deletes a report from Asset Panda. |
| [Generate Report](actions/generate-report.md) | read | Generates a report in Asset Panda. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from Asset Panda. |
| [Update Report](actions/update-report.md) | update | Updates a report in Asset Panda. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Settings](actions/retrieve-settings.md) | read | Retrieves settings from Asset Panda. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List User Templates](actions/list-user-templates.md) | read | Retrieves user templates from Asset Panda. |
| [Retrieve Self Details](actions/retrieve-self-details.md) | read | Retrieves your user details from Asset Panda. |
| [Update User](actions/update-user.md) | update | Updates a user in Asset Panda. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Asset Panda. |
| [List Users](actions/list-users.md) | read | Retrieves users from Asset Panda. |

