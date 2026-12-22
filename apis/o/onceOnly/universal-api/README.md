# <img src="https://images.mindcloud.co/apps/icons/images-1_1775062225384.png" alt="OnceOnly logo" width="28" height="28"> OnceOnly: Universal API

OnceOnly is an execution-safety and governance API for idempotency checks, AI leases, run events, tools, policies, and agent controls.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/onceOnly/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://onceonly.tech/
- **Vendor API docs:** https://docs.onceonly.tech/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onceOnly/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Agent](actions/disable-agent.md) | update | Disables an agent in OnceOnly. |
| [Enable Agent](actions/enable-agent.md) | update | Enables an agent in OnceOnly. |
| [Get Agent Metrics](actions/get-agent-metrics.md) | read | Retrieves agent metrics from OnceOnly. |
| [List Agent Logs](actions/list-agent-logs.md) | read | Retrieves agent logs from OnceOnly. |

### Ai Lease

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Lease](actions/cancel-lease.md) | update | Cancels an AI lease in OnceOnly. |
| [Check Status](actions/check-status.md) | read | Retrieves AI lease status from OnceOnly. |
| [Complete Lease](actions/complete-lease.md) | update | Completes an AI lease in OnceOnly. |
| [Create Lease](actions/create-lease.md) | create | Creates an AI lease in OnceOnly. |
| [Extend Lease](actions/extend-lease.md) | update | Extends an AI lease in OnceOnly. |
| [Fail Lease](actions/fail-lease.md) | update | Marks an AI lease as failed in OnceOnly. |

### Ai Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Result](actions/get-result.md) | read | Retrieves an AI task result from OnceOnly. |

### Ai Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run AI Task](actions/run-ai-task.md) | create | Runs an AI task in OnceOnly. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Run Event](actions/create-run-event.md) | create | Creates a run event in OnceOnly. |
| [List Recent Namespace Events](actions/list-recent-namespace-events.md) | read | Retrieves recent namespace events from OnceOnly. |

### Lock

| Action | Operation | Description |
| --- | --- | --- |
| [Check Lock](actions/check-lock.md) | create | Checks an idempotency lock in OnceOnly. |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Policy](actions/create-or-update-policy.md) | update | Creates or updates a policy in OnceOnly. |
| [Create Policy From Template](actions/create-policy-from-template.md) | create | Creates a policy from a template in OnceOnly. |
| [Get Policy](actions/get-policy.md) | read | Retrieves a policy from OnceOnly. |
| [List Policies](actions/list-policies.md) | read | Retrieves policies from OnceOnly. |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Run Timeline](actions/get-run-timeline.md) | read | Retrieves a run timeline from OnceOnly. |
| [List Runs](actions/list-runs.md) | read | Retrieves runs from OnceOnly. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Tool](actions/create-or-update-tool.md) | create | Creates or updates a tool in OnceOnly. |
| [Delete Tool](actions/delete-tool.md) | delete | Deletes a tool from OnceOnly. |
| [Get Tool](actions/get-tool.md) | read | Retrieves a tool from OnceOnly. |
| [List Tools](actions/list-tools.md) | read | Retrieves tools from OnceOnly. |
| [Toggle Tool](actions/toggle-tool.md) | update | Updates a tool's enabled status in OnceOnly. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves usage details from OnceOnly. |
| [Get Usage For All Kinds](actions/get-usage-for-all-kinds.md) | read | Retrieves usage details for all kinds from OnceOnly. |

