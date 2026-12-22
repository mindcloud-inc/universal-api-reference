# <img src="https://images.mindcloud.co/apps/icons/rotacloud-icon_1776113204130.png" alt="RotaCloud logo" width="28" height="28"> RotaCloud: Universal API

RotaCloud API integration for workforce scheduling, leave, attendance, users, shifts, and related admin operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rotaCloud/latest
- **Category:** Productivity / Scheduling
- **Actions:** 126
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rotacloud.com
- **Vendor API docs:** https://help.rotacloud.com/en/articles/2987763-custom-integrations-using-the-rotacloud-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (126)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read | Lists accounts in RotaCloud. |

### Active Terminal

| Action | Operation | Description |
| --- | --- | --- |
| [Close Active Terminal](actions/close-active-terminal.md) | delete |  |
| [Launch Active Terminal](actions/launch-active-terminal.md) | create | Launches a terminal in RotaCloud. |
| [List Active Terminals](actions/list-active-terminals.md) | read | Lists active terminals in RotaCloud. |
| [Ping Active Terminal](actions/ping-active-terminal.md) | update | Pings an active terminal in RotaCloud. |

### Attendance Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attendance Record](actions/create-attendance-record.md) | create | Creates an attendance record in RotaCloud. |
| [Delete Attendance Record](actions/delete-attendance-record.md) | delete | Deletes an attendance record from RotaCloud. |
| [Get Attendance Record](actions/get-attendance-record.md) | read | Retrieves an attendance record from RotaCloud. |
| [List Attendance Records](actions/list-attendance-records.md) | read | Lists attendance records in RotaCloud. |
| [Update Attendance Record](actions/update-attendance-record.md) | update | Updates an attendance record in RotaCloud. |

### Auth Context

| Action | Operation | Description |
| --- | --- | --- |
| [List Auth Context](actions/list-auth-context.md) | read |  |

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Create Availability](actions/create-availability.md) | create | Creates availability in RotaCloud. |
| [Delete Availability](actions/delete-availability.md) | delete |  |
| [List Availability](actions/list-availability.md) | read | Retrieves availability from RotaCloud. |
| [Update Availability](actions/update-availability.md) | update |  |

### Clocked In User

| Action | Operation | Description |
| --- | --- | --- |
| [Clock In User](actions/clock-in-user.md) | create |  |
| [Clock Out User](actions/clock-out-user.md) | update |  |
| [Get Clocked In User](actions/get-clocked-in-user.md) | read | Retrieves a clocked in user from RotaCloud. |
| [List Clocked In Users](actions/list-clocked-in-users.md) | read | Lists clocked in users in RotaCloud. |

### Daily Budget

| Action | Operation | Description |
| --- | --- | --- |
| [List Daily Budgets](actions/list-daily-budgets.md) | read |  |
| [Update Daily Budgets Batch](actions/update-daily-budgets-batch.md) | update |  |

### Daily Revenue

| Action | Operation | Description |
| --- | --- | --- |
| [List Daily Revenue](actions/list-daily-revenue.md) | read |  |
| [Update Daily Revenue Batch](actions/update-daily-revenue-batch.md) | update |  |

### Day Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Day Note](actions/create-day-note.md) | create | Creates a day note in RotaCloud. |
| [Create Day Note V2](actions/create-day-note-v2.md) | create |  |
| [Delete Day Note](actions/delete-day-note.md) | delete | Deletes a day note from RotaCloud. |
| [Delete Day Note V2](actions/delete-day-note-v2.md) | delete |  |
| [Get Day Note](actions/get-day-note.md) | read | Retrieves a day note from RotaCloud. |
| [Get Day Note V2](actions/get-day-note-v2.md) | read |  |
| [List Day Notes](actions/list-day-notes.md) | read | Lists day notes in RotaCloud. |
| [List Day Notes V2](actions/list-day-notes-v2.md) | read |  |
| [Update Day Note](actions/update-day-note.md) | update | Updates a day note in RotaCloud. |
| [Update Day Note V2](actions/update-day-note-v2.md) | update |  |

### Day Off

| Action | Operation | Description |
| --- | --- | --- |
| [Create Day Off](actions/create-day-off.md) | create | Creates days off in RotaCloud. |
| [Delete Day Off](actions/delete-day-off.md) | delete |  |
| [List Days Off](actions/list-days-off.md) | read | Lists days off in RotaCloud. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a document in RotaCloud. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from RotaCloud. |
| [Get Document](actions/get-document.md) | read |  |
| [List Documents](actions/list-documents.md) | read | Lists documents in RotaCloud. |
| [Update Document](actions/update-document.md) | update | Updates a document in RotaCloud. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a group in RotaCloud. |
| [Delete Group](actions/delete-group.md) | delete | Deletes a group from RotaCloud. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from RotaCloud. |
| [List Groups](actions/list-groups.md) | read | Lists groups in RotaCloud. |
| [Update Group](actions/update-group.md) | update | Updates a group in RotaCloud. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Leave Embargo

| Action | Operation | Description |
| --- | --- | --- |
| [Create Leave Embargo](actions/create-leave-embargo.md) | create | Creates a leave embargo in RotaCloud. |
| [Delete Leave Embargo](actions/delete-leave-embargo.md) | delete | Deletes a leave embargo from RotaCloud. |
| [Get Leave Embargo](actions/get-leave-embargo.md) | read | Retrieves a leave embargo from RotaCloud. |
| [List Leave Embargoes](actions/list-leave-embargoes.md) | read | Lists leave embargoes in RotaCloud. |
| [Update Leave Embargo](actions/update-leave-embargo.md) | update | Updates a leave embargo in RotaCloud. |

### Leave Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Leave Entry](actions/create-leave-entry.md) | create | Creates a leave record in RotaCloud. |
| [Delete Leave Entry](actions/delete-leave-entry.md) | delete | Deletes a leave record from RotaCloud. |
| [Get Leave Entry](actions/get-leave-entry.md) | read | Retrieves a leave record from RotaCloud. |
| [List Leave Entries](actions/list-leave-entries.md) | read | Lists leave records in RotaCloud. |
| [Update Leave Entry](actions/update-leave-entry.md) | update | Updates a leave record in RotaCloud. |

### Leave Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Leave Request](actions/create-leave-request.md) | create | Requests leave in RotaCloud. |
| [Delete Leave Request](actions/delete-leave-request.md) | delete | Deletes a leave request from RotaCloud. |
| [Get Leave Request](actions/get-leave-request.md) | read | Retrieves a leave request from RotaCloud. |
| [List Leave Requests](actions/list-leave-requests.md) | read | Lists leave requests in RotaCloud. |
| [Update Leave Request](actions/update-leave-request.md) | update |  |

### Leave Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Leave Types](actions/list-leave-types.md) | read | Lists leave types in RotaCloud. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a location in RotaCloud. |
| [Delete Location](actions/delete-location.md) | delete | Deletes a location from RotaCloud. |
| [Get Location](actions/get-location.md) | read | Retrieves a location from RotaCloud. |
| [List Locations](actions/list-locations.md) | read | Lists locations in RotaCloud. |
| [Update Location](actions/update-location.md) | update | Updates a location in RotaCloud. |

### Logbook Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Logbook Category](actions/create-logbook-category.md) | create |  |
| [Delete Logbook Category](actions/delete-logbook-category.md) | delete |  |
| [Get Logbook Category](actions/get-logbook-category.md) | read |  |
| [List Logbook Categories](actions/list-logbook-categories.md) | read |  |
| [Update Logbook Category](actions/update-logbook-category.md) | update |  |

### Logbook Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Logbook Entry](actions/create-logbook-entry.md) | create |  |
| [Delete Logbook Entry](actions/delete-logbook-entry.md) | delete |  |
| [Get Logbook Entry](actions/get-logbook-entry.md) | read |  |
| [List Logbook Entries](actions/list-logbook-entries.md) | read |  |
| [Update Logbook Entry](actions/update-logbook-entry.md) | update |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Lists your messages in RotaCloud. |
| [Send Message](actions/send-message.md) | create | Sends a message in RotaCloud. |

### Onboarding Link

| Action | Operation | Description |
| --- | --- | --- |
| [Resend Onboarding Link](actions/resend-onboarding-link.md) | create |  |

### Onboarding Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Onboarding Request](actions/create-onboarding-request.md) | create |  |
| [Update User Onboarding](actions/update-user-onboarding.md) | update |  |

### Pin

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pin](actions/get-pin.md) | read |  |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create | Creates a role in RotaCloud. |
| [Delete Role](actions/delete-role.md) | delete | Deletes a role from RotaCloud. |
| [Get Role](actions/get-role.md) | read | Retrieves a role from RotaCloud. |
| [List Roles](actions/list-roles.md) | read | Lists roles in RotaCloud. |
| [Update Role](actions/update-role.md) | update | Updates a role in RotaCloud. |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [List Settings](actions/list-settings.md) | read | Lists account settings in RotaCloud. |

### Shift

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Shifts](actions/acknowledge-shifts.md) | update | Acknowledges shifts in RotaCloud. |
| [Create Shift](actions/create-shift.md) | create | Creates a shift in RotaCloud. |
| [Delete Shift](actions/delete-shift.md) | delete | Deletes a shift from RotaCloud. |
| [Delete Shifts Batch](actions/delete-shifts-batch.md) | delete |  |
| [Get Shift](actions/get-shift.md) | read | Retrieves a shift from RotaCloud. |
| [List Shifts](actions/list-shifts.md) | read | Lists shifts in RotaCloud. |
| [Publish Shifts](actions/publish-shifts.md) | update | Publishes shifts in RotaCloud. |
| [Unpublish Shifts](actions/unpublish-shifts.md) | delete | Unpublishes shifts in RotaCloud. |
| [Update Shift](actions/update-shift.md) | update | Updates a shift in RotaCloud. |
| [Update Shifts Batch](actions/update-shifts-batch.md) | update |  |

### Shift Drop Request

| Action | Operation | Description |
| --- | --- | --- |
| [Update Shift Drop Request](actions/update-shift-drop-request.md) | update |  |

### Shift History Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shift History](actions/get-shift-history.md) | read |  |

### Shift Swap Request

| Action | Operation | Description |
| --- | --- | --- |
| [Update Shift Swap Request](actions/update-shift-swap-request.md) | update |  |

### Terminal

| Action | Operation | Description |
| --- | --- | --- |
| [Close Terminal](actions/close-terminal.md) | delete | Closes a terminal in RotaCloud. |
| [Create Terminal](actions/create-terminal.md) | create | Creates a terminal in RotaCloud. |
| [Get Terminal](actions/get-terminal.md) | read | Retrieves a terminal from RotaCloud. |
| [List Terminals](actions/list-terminals.md) | read | Lists terminals in RotaCloud. |
| [Update Terminal](actions/update-terminal.md) | update | Updates a terminal in RotaCloud. |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timezone](actions/get-timezone.md) | read | Retrieves a timezone from RotaCloud. |
| [List Timezones](actions/list-timezones.md) | read | Lists timezones in RotaCloud. |

### Toil Accrual

| Action | Operation | Description |
| --- | --- | --- |
| [Create TOIL Accrual](actions/create-toil-accrual.md) | create | Creates a toil accrual record in RotaCloud. |
| [Delete TOIL Accrual](actions/delete-toil-accrual.md) | delete | Deletes a toil accrual record from RotaCloud. |
| [Get Toil Accrual](actions/get-toil-accrual.md) | read | Retrieves a toil accrual record from RotaCloud. |
| [List Toil Accruals](actions/list-toil-accruals.md) | read | Lists toil accruals in RotaCloud. |

### Toil Allowance

| Action | Operation | Description |
| --- | --- | --- |
| [List Toil Allowance](actions/list-toil-allowance.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a user in RotaCloud. |
| [Create Users Onboarding Batch V2](actions/create-users-onboarding-batch-v2.md) | create |  |
| [Create Users V2](actions/create-users-v2.md) | create |  |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from RotaCloud. |
| [Get User](actions/get-user.md) | read | Retrieves a user from RotaCloud. |
| [List Users](actions/list-users.md) | read | Lists users in RotaCloud. |
| [Update User](actions/update-user.md) | update | Updates a user in RotaCloud. |

### User Break

| Action | Operation | Description |
| --- | --- | --- |
| [End User Break](actions/end-user-break.md) | update | Ends a user's break in RotaCloud. |
| [Start User Break](actions/start-user-break.md) | update |  |

