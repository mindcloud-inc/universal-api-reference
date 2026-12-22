# <img src="https://images.mindcloud.co/apps/icons/digitink_1775491391234.png" alt="Digit.ink logo" width="28" height="28"> Digit.ink: Universal API

Issue and manage digital credentials, badges, batches, and stacks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/digitink/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.digit.ink/
- **Vendor API docs:** https://app.digit.ink/api/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Issuer Profile](actions/get-issuer-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitink/actions/get-issuer-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch](actions/get-batch.md) | read |  |
| [List Batches](actions/list-batches.md) | read |  |

### Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credential](actions/get-credential.md) | read |  |
| [Get Credential Stack](actions/get-credential-stack.md) | read |  |
| [Issue Credentials](actions/issue-credentials.md) | create |  |
| [List Credentials](actions/list-credentials.md) | read |  |

### Issuer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issuer Profile](actions/get-issuer-profile.md) | read |  |

### Stack

| Action | Operation | Description |
| --- | --- | --- |
| [Add Batch To Stack](actions/add-batch-to-stack.md) | update |  |
| [Create Stack](actions/create-stack.md) | create |  |
| [Delete Stacks](actions/delete-stacks.md) | delete |  |
| [Get Stack](actions/get-stack.md) | read |  |
| [List Stacks](actions/list-stacks.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

