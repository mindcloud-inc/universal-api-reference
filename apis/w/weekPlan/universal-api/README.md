# <img src="https://images.mindcloud.co/apps/icons/weekplan-icon-square_1776180945418.png" alt="Week Plan logo" width="28" height="28"> Week Plan: Universal API

Access Week Plan workspaces, tasks, lists, roles, plans, recurrences, and user resources through the Week Plan v2 API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weekPlan/latest
- **Category:** Productivity / Project Management
- **Actions:** 56
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://weekplan.net
- **Vendor API docs:** https://weekplan.net/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workspaces](actions/get-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (56)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action](actions/get-action.md) | read |  |
| [Get Actions in Date Range](actions/get-actions-in-date-range.md) | read |  |
| [Get Day Actions](actions/get-day-actions.md) | read |  |
| [Get High Impact Actions](actions/get-high-impact-actions.md) | read |  |
| [Get Inbox Actions](actions/get-inbox-actions.md) | read |  |
| [Get Meeting Actions](actions/get-meeting-actions.md) | read |  |
| [Search Actions](actions/search-actions.md) | read |  |

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Actions](actions/bulk-update-actions.md) | update |  |
| [Complete Action](actions/complete-action.md) | update |  |
| [Create Action](actions/create-action.md) | create |  |
| [Create Promotion](actions/create-promotion.md) | create |  |
| [Delete Action](actions/delete-action.md) | delete |  |
| [Delete Promotion](actions/delete-promotion.md) | delete |  |
| [Delete Recurrence Exception](actions/delete-recurrence-exception.md) | delete |  |
| [Get Actions By Repetition and Date](actions/get-actions-by-repetition-and-date.md) | read |  |
| [Patch Action](actions/patch-action.md) | update |  |
| [Patch Event Action](actions/patch-event-action.md) | update |  |
| [Reorder Actions](actions/reorder-actions.md) | update |  |
| [Reorder Goal Actions](actions/reorder-goal-actions.md) | update |  |
| [Reorder Objective Actions](actions/reorder-objective-actions.md) | update |  |
| [Reorder Role Actions](actions/reorder-role-actions.md) | update |  |
| [Reorder Subtasks](actions/reorder-subtasks.md) | update |  |
| [Update Action](actions/update-action.md) | update |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoices](actions/get-invoices.md) | read |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |
| [Delete List](actions/delete-list.md) | delete |  |
| [Get Board Lists](actions/get-board-lists.md) | read |  |
| [Get Lists](actions/get-lists.md) | read |  |
| [Get Lists Raw](actions/get-lists-raw.md) | read |  |
| [Update List](actions/update-list.md) | update |  |

### Objectives

| Action | Operation | Description |
| --- | --- | --- |
| [Get Objective Lists](actions/get-objective-lists.md) | read |  |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create |  |
| [Delete Role](actions/delete-role.md) | delete |  |
| [Get Role Lists](actions/get-role-lists.md) | read |  |
| [Update Default Role](actions/update-default-role.md) | update |  |
| [Update Role](actions/update-role.md) | update |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Week Plan](actions/get-week-plan.md) | read |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create |  |
| [Login Session MFA](actions/login-session-mfa.md) | create |  |
| [Logout Session](actions/logout-session.md) | delete |  |
| [Refresh Session Token](actions/refresh-session-token.md) | create |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add User Email](actions/add-user-email.md) | update |  |
| [Change User Email](actions/change-user-email.md) | update |  |
| [Deactivate User](actions/deactivate-user.md) | update |  |
| [Deauthorize User Email](actions/deauthorize-user-email.md) | update |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Extend User Trial](actions/extend-user-trial.md) | update |  |
| [Forgot Password](actions/forgot-password.md) | create |  |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get Pro Licenses](actions/get-pro-licenses.md) | read |  |
| [Resend Verify Email](actions/resend-verify-email.md) | read |  |
| [Sign Up User](actions/sign-up-user.md) | create |  |
| [Update Password](actions/update-password.md) | update |  |
| [Update User](actions/update-user.md) | update |  |
| [Update User Product](actions/update-user-product.md) | update |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspaces](actions/get-workspaces.md) | read |  |

