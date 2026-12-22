# <img src="https://images.mindcloud.co/apps/icons/send-safely_1774042817307.png" alt="SendSafely logo" width="28" height="28"> SendSafely: Universal API

Secure file exchange and workspace management for SendSafely packages, recipients, directories, files, and contact groups.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendSafely/latest
- **Category:** Content & Files / Storage
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.sendsafely.com/
- **Vendor API docs:** https://rest-api-docs.sendsafely.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Credentials](actions/verify-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/verify-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Activity Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Activity Log](actions/get-workspace-activity-log.md) | read |  |

### Collaborator

| Action | Operation | Description |
| --- | --- | --- |
| [List Collaborators](actions/list-collaborators.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Credentials](actions/verify-credentials.md) | read |  |

### Contact Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Group Member](actions/add-contact-group-member.md) | update |  |
| [Add Contact Group to Package](actions/add-contact-group-to-package.md) | update |  |
| [Create Contact Group](actions/create-contact-group.md) | create |  |
| [Delete Contact Group](actions/delete-contact-group.md) | delete |  |
| [Delete Contact Group from Package](actions/delete-contact-group-from-package.md) | update |  |
| [Get Contact Group](actions/get-contact-group.md) | read |  |
| [List User Contact Groups](actions/list-user-contact-groups.md) | read |  |
| [Remove Contact Group Member](actions/remove-contact-group-member.md) | update |  |

### Directory

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subdirectory](actions/create-subdirectory.md) | create |  |
| [Delete Directory](actions/delete-directory.md) | delete |  |
| [Get Directory](actions/get-directory.md) | read |  |
| [Move Directory](actions/move-directory.md) | update |  |
| [Rename Directory](actions/rename-directory.md) | update |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Add File](actions/add-file.md) | create |  |
| [Copy File To Workspace](actions/copy-file-to-workspace.md) | create |  |
| [Delete Package File](actions/delete-package-file.md) | delete |  |
| [Get File Information](actions/get-file-information.md) | read |  |
| [Move Workspace File](actions/move-workspace-file.md) | update |  |
| [Update File](actions/update-file.md) | update |  |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Create Package](actions/create-package.md) | create |  |
| [Delete Package](actions/delete-package.md) | delete |  |
| [Finalize Package](actions/finalize-package.md) | update |  |
| [Get Package Information](actions/get-package-information.md) | read |  |
| [List Archived Packages](actions/list-archived-packages.md) | read |  |
| [List Received Packages](actions/list-received-packages.md) | read |  |
| [List Sent Packages](actions/list-sent-packages.md) | read |  |
| [List Workspace Packages](actions/list-workspace-packages.md) | read |  |
| [Search Package](actions/search-package.md) | read |  |
| [Update Package](actions/update-package.md) | update |  |

### Package Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List Package Permissions](actions/list-package-permissions.md) | read |  |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Add Recipient](actions/add-recipient.md) | create |  |
| [Add Recipients](actions/add-recipients.md) | create |  |
| [Delete Recipients](actions/delete-recipients.md) | delete |  |
| [Get Recipient](actions/get-recipient.md) | read |  |
| [Remove Recipient](actions/remove-recipient.md) | delete |  |
| [Update Recipient](actions/update-recipient.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read |  |

