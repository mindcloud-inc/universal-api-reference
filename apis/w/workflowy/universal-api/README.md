# <img src="https://images.mindcloud.co/apps/icons/workflowy_1773340317066.png" alt="Workflowy logo" width="28" height="28"> Workflowy: Universal API

Manage Workflowy nodes, search lists, and organize content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/workflowy/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://workflowy.com
- **Vendor API docs:** https://beta.workflowy.com/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Targets](actions/list-targets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workflowy/actions/list-targets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Node

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Node](actions/complete-node.md) | update | Marks a Workflowy node as completed. |
| [Create Node](actions/create-node.md) | create | Creates a new node in Workflowy. |
| [Delete Node](actions/delete-node.md) | delete | Deletes an existing node from Workflowy. |
| [Export All Nodes](actions/export-all-nodes.md) | read | Retrieves all Workflowy nodes as a flat list. |
| [List Nodes](actions/list-nodes.md) | read | Retrieves child nodes from Workflowy for a parent. |
| [Move Node](actions/move-node.md) | update | Moves a node to a new parent in Workflowy. |
| [Retrieve Node](actions/retrieve-node.md) | read | Retrieves a Workflowy node by target or ID. |
| [Uncomplete Node](actions/uncomplete-node.md) | update | Marks a Workflowy node as not completed. |
| [Update Node](actions/update-node.md) | update | Updates an existing node in Workflowy. |

### Target

| Action | Operation | Description |
| --- | --- | --- |
| [List Targets](actions/list-targets.md) | read | Retrieves available targets from the Workflowy account. |

