# <img src="https://images.mindcloud.co/apps/icons/hitl_1775852853556.png" alt="HITL Platform logo" width="28" height="28"> HITL Platform: Universal API

HITL.sh routes reviews and approvals to human reviewers through loops and requests, giving teams API access for loop management, request submission, and response handling.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hITLPlatform/latest
- **Category:** Productivity / Project Management
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hitl.sh/
- **Vendor API docs:** https://docs.hitl.sh/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test API Key](actions/test-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/test-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Request Feedback](actions/add-request-feedback.md) | create |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Loop](actions/create-loop.md) | create |  |
| [Delete Loop](actions/delete-loop.md) | delete |  |
| [Get Loop](actions/get-loop.md) | read |  |
| [List Loops](actions/list-loops.md) | read |  |
| [Update Loop](actions/update-loop.md) | update |  |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [List Loop Members](actions/list-loop-members.md) | read |  |
| [Remove Loop Member](actions/remove-loop-member.md) | delete |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Request](actions/cancel-request.md) | delete |  |
| [Create Request](actions/create-request.md) | create |  |
| [Get Request](actions/get-request.md) | read |  |
| [List Loop Requests](actions/list-loop-requests.md) | read |  |
| [List Requests](actions/list-requests.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Test API Key](actions/test-api-key.md) | read |  |

