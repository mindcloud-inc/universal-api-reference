# <img src="https://images.mindcloud.co/apps/icons/favicon-api-docs-platrum-ru-48x48_1776946990530.png" alt="Platrum logo" width="28" height="28"> Platrum: Universal API

Platrum is a company management platform for company structure, tasks, knowledge base, finance, training, password storage, and internal operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/platrum/latest
- **Category:** Productivity / Project Management
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://platrum.com
- **Vendor API docs:** http://api.docs.platrum.ru

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List profiles](actions/list-profiles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/platrum/actions/list-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List cashboxes](actions/list-cashboxes.md) | read | Retrieves cashboxes from Platrum. |

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Delete board](actions/delete-board.md) | delete | Deletes a board from Platrum. |
| [List task boards](actions/list-task-boards.md) | read | Retrieves task boards from Platrum. |
| [Save board](actions/save-board.md) | create | Creates or updates a board in Platrum. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List finance categories](actions/list-finance-categories.md) | read | Retrieves finance transaction types from Platrum. |
| [List item categories](actions/list-item-categories.md) | read | Retrieves store item categories from Platrum. |
| [List password categories](actions/list-password-categories.md) | read | Retrieves password categories from Platrum. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Save counterparty](actions/save-counterparty.md) | create | Creates or updates a counterparty in Platrum. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [List org blocks](actions/list-org-blocks.md) | read | Retrieves organization blocks from Platrum. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List active workers](actions/list-active-workers.md) | read | Retrieves active worker positions from Platrum. |
| [List staff](actions/list-staff.md) | read | Retrieves staff members from Platrum. |
| [List workers](actions/list-workers.md) | read | Retrieves all worker positions from Platrum. |

### Exchange Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Get exchange rate](actions/get-exchange-rate.md) | read | Retrieves a Platrum currency exchange rate by date. |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [List budget requests](actions/list-budget-requests.md) | read | Retrieves budget requests from Platrum. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Archive space](actions/archive-space.md) | delete | Archives a knowledge space in Platrum and deletes its articles. |
| [List spaces](actions/list-spaces.md) | read | Retrieves knowledge spaces from Platrum. |
| [Save space](actions/save-space.md) | create | Creates or updates a knowledge space in Platrum. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List store items](actions/list-store-items.md) | read | Retrieves store items from Platrum. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Delete article](actions/delete-article.md) | delete | Deletes a knowledge article from Platrum. |
| [Get article](actions/get-article.md) | read | Retrieves a knowledge article from Platrum by ID. |
| [List articles](actions/list-articles.md) | read | Retrieves knowledge articles from Platrum. |
| [Save article](actions/save-article.md) | create | Creates or updates a knowledge article in Platrum. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List active currencies](actions/list-active-currencies.md) | read | Retrieves active currencies from Platrum. |
| [List currencies](actions/list-currencies.md) | read | Retrieves currencies from Platrum. |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [List courses](actions/list-courses.md) | read | Retrieves courses from Platrum. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List schedules](actions/list-schedules.md) | read | Retrieves work schedules from Platrum. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [List passwords](actions/list-passwords.md) | read | Retrieves passwords from Platrum. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create task](actions/create-task.md) | create | Creates a new task in Platrum. |
| [Get task](actions/get-task.md) | read | Retrieves a task from Platrum by ID. |
| [List board tasks](actions/list-board-tasks.md) | read | Retrieves tasks from a Platrum board. |
| [List tasks](actions/list-tasks.md) | read | Finds tasks in Platrum by filter. |
| [Remove task](actions/remove-task.md) | delete | Deletes a task from Platrum. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List profiles](actions/list-profiles.md) | read | Retrieves profiles from Platrum. |

