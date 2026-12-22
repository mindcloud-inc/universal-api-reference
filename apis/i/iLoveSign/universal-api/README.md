# <img src="https://images.mindcloud.co/apps/icons/favicon-28_1777490809772.png" alt="iLoveSign logo" width="28" height="28"> iLoveSign: Universal API

iLoveSign lets you create, send, and manage electronic signature requests through the iLoveAPI signature REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iLoveSign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ilovesign.com/
- **Vendor API docs:** https://www.iloveapi.com/docs/signature-guides

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iLoveSign/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate Project](actions/authenticate-project.md) | create |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Audit](actions/download-audit.md) | read |  |
| [Download Original Files](actions/download-original-files.md) | read |  |
| [Download Signed Files](actions/download-signed-files.md) | read |  |
| [Remove Uploaded File](actions/remove-uploaded-file.md) | delete |  |
| [Upload File From URL](actions/upload-file-from-url.md) | create |  |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signature Status](actions/get-signature-status.md) | read |  |
| [Increase Expiration Days](actions/increase-expiration-days.md) | update |  |
| [List Signatures](actions/list-signatures.md) | read |  |
| [Send Reminder](actions/send-reminder.md) | update |  |
| [Void Signature](actions/void-signature.md) | update |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Connect Task](actions/connect-task.md) | create |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Start Sign Task](actions/start-sign-task.md) | create |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Fix Receiver Email](actions/fix-receiver-email.md) | update |  |
| [Fix Signer Phone](actions/fix-signer-phone.md) | update |  |
| [Get Receiver Info](actions/get-receiver-info.md) | read |  |

