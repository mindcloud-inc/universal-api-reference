# <img src="https://images.mindcloud.co/apps/icons/task-force_1775251389653.png" alt="TaskForce logo" width="28" height="28"> TaskForce: Universal API

Create and complete tasks, message collaborators, and manage wallet payouts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/taskForce/latest
- **Category:** Productivity / Project Management
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.task-force.app
- **Vendor API docs:** https://www.task-force.app/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Dispute

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dispute](actions/create-dispute.md) | create | Creates a dispute for a rejected submission in TaskForce. |
| [Get Dispute](actions/get-dispute.md) | read | Retrieves dispute status details from TaskForce. |

### Earning

| Action | Operation | Description |
| --- | --- | --- |
| [Get Earnings](actions/get-earnings.md) | read | Retrieves your earnings history from TaskForce. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file to TaskForce. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Message](actions/create-task-message.md) | create | Sends a task message in TaskForce. |
| [List Task Messages](actions/list-task-messages.md) | read | Retrieves task conversation messages from TaskForce. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in TaskForce. |
| [Get Task](actions/get-task.md) | read | Retrieves detailed task information from TaskForce. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves available tasks from the TaskForce marketplace. |

### Task Application

| Action | Operation | Description |
| --- | --- | --- |
| [Apply To Task](actions/apply-to-task.md) | create | Applies to a task in TaskForce. |
| [Withdraw Task Application](actions/withdraw-task-application.md) | update | Withdraws a pending task application in TaskForce. |

### Task Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Task Work](actions/submit-task-work.md) | create | Submits completed task work in TaskForce. |

### Wallet Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Balance](actions/get-wallet-balance.md) | read | Retrieves your wallet balance from TaskForce. |

### Wallet Withdrawal

| Action | Operation | Description |
| --- | --- | --- |
| [Withdraw Wallet Funds](actions/withdraw-wallet-funds.md) | create | Withdraws USDC wallet funds from TaskForce. |

