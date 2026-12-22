# <img src="https://images.mindcloud.co/apps/icons/mint-blue_1775149671545.jpeg" alt="mintBlue logo" width="28" height="28"> mintBlue: Universal API

mintBlue provides blockchain-backed data storage and automation APIs for transactions, projects, and event listeners.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mintBlue/latest
- **Category:** Content & Files / Storage
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mintblue.com
- **Vendor API docs:** https://mintblue.gitlab.io/sdk/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mintBlue/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create Access Token](actions/create-access-token.md) | create | Creates a new access token in mintBlue. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Listener](actions/create-event-listener.md) | create | Creates a new event listener in mintBlue. |
| [Get Event Listener](actions/get-event-listener.md) | read | Retrieves an event listener from mintBlue. |
| [List Event Listeners](actions/list-event-listeners.md) | read | Retrieves event listeners from mintBlue. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in mintBlue. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from mintBlue. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from mintBlue. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from mintBlue. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in mintBlue. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create | Creates a new transaction in mintBlue. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from mintBlue. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from mintBlue. |

