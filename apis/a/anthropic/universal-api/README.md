# <img src="https://images.mindcloud.co/apps/icons/anthropic_1773066096802.png" alt="Anthropic logo" width="28" height="28"> Anthropic: Universal API

Generate text, write code, and build AI agents with Claude.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/anthropic/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.anthropic.com
- **Vendor API docs:** https://platform.claude.com/docs/en/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Cost Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cost Report](actions/get-cost-report.md) | read | Retrieves the current Anthropic cost report. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes an uploaded file from Anthropic. |
| [Download File](actions/download-file.md) | read | Downloads content for an Anthropic file. |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves metadata for an Anthropic file. |
| [List Files](actions/list-files.md) | read | Retrieves uploaded files from the Anthropic account. |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Anthropic. |

### Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invite](actions/create-invite.md) | create | Creates an invite for the Anthropic organization. |
| [Delete Invite](actions/delete-invite.md) | delete | Deletes an invite from the Anthropic organization. |
| [List Invites](actions/list-invites.md) | read | Retrieves invites for the Anthropic organization. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Count Message Tokens](actions/count-message-tokens.md) | read | Counts tokens in an Anthropic message request. |
| [Create Message](actions/create-message.md) | create | Creates the next message in an Anthropic conversation. |

### Message Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Message Batch](actions/cancel-message-batch.md) | update | Cancels a message batch in Anthropic. |
| [Create Message Batch](actions/create-message-batch.md) | create | Creates a new message batch in Anthropic. |
| [Delete Message Batch](actions/delete-message-batch.md) | delete | Deletes a message batch from Anthropic. |
| [List Message Batches](actions/list-message-batches.md) | read | Retrieves message batches from the Anthropic account. |
| [Retrieve Message Batch](actions/retrieve-message-batch.md) | read | Retrieves a message batch from Anthropic. |

### Message Batch Result

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Message Batch Results](actions/retrieve-message-batch-results.md) | read | Retrieves results for an Anthropic message batch. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model](actions/get-model.md) | read | Retrieves a specific model from Anthropic. |
| [List Models](actions/list-models.md) | read | Retrieves available API models from Anthropic. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Organization](actions/get-current-organization.md) | read | Retrieves the current Anthropic organization details. |

### Skill

| Action | Operation | Description |
| --- | --- | --- |
| [Create Skill](actions/create-skill.md) | create | Creates a new skill in Anthropic. |
| [Delete Skill](actions/delete-skill.md) | delete | Deletes a specific skill from Anthropic. |
| [Get Skill](actions/get-skill.md) | read | Retrieves a specific skill from Anthropic. |
| [List Skills](actions/list-skills.md) | read | Retrieves skills from the Anthropic account. |

### Skill Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Skill Versions](actions/list-skill-versions.md) | read | Retrieves versions for an Anthropic skill. |

### Usage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Messages Usage Report](actions/get-messages-usage-report.md) | read | Retrieves the Anthropic messages usage report. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users in the Anthropic organization. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a workspace in the Anthropic organization. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces in the Anthropic organization. |

### Workspace Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace Member](actions/create-workspace-member.md) | create | Adds a member to an Anthropic workspace. |

