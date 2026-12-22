# <img src="https://images.mindcloud.co/apps/icons/office-clip_1775571641733.png" alt="OfficeClip logo" width="28" height="28"> OfficeClip: Universal API

Manage contacts, tasks, events, timesheets, expenses, and tracker cases

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/officeClip/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 92
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.officeclip.com
- **Vendor API docs:** https://app.officeclip.com/swagger/ui/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (92)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Detail](actions/create-account-detail.md) | create | Creates an account in OfficeClip. |
| [Delete Account Detail](actions/delete-account-detail.md) | delete | Deletes an account from OfficeClip. |
| [Get Account Detail](actions/get-account-detail.md) | read | Retrieves an account from OfficeClip. |
| [List Account Children](actions/list-account-children.md) | read | Retrieves account child lists from OfficeClip. |
| [List Account Lists](actions/list-account-lists.md) | read | Retrieves account lists from OfficeClip. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from OfficeClip. |
| [Update Account Detail](actions/update-account-detail.md) | update | Updates an account in OfficeClip. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Detail](actions/create-contact-detail.md) | create | Creates a contact in OfficeClip. |
| [Delete Contact Detail](actions/delete-contact-detail.md) | delete | Deletes a contact from OfficeClip. |
| [Get Contact Detail](actions/get-contact-detail.md) | read | Retrieves a contact from OfficeClip. |
| [List Contact Children](actions/list-contact-children.md) | read | Retrieves contact child lists from OfficeClip. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from OfficeClip. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from OfficeClip. |
| [Update Contact Detail](actions/update-contact-detail.md) | update | Updates a contact in OfficeClip. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Detail](actions/create-event-detail.md) | create | Creates an event in OfficeClip. |
| [Delete Event Detail](actions/delete-event-detail.md) | delete | Deletes an event from OfficeClip. |
| [Get Event Detail](actions/get-event-detail.md) | read | Retrieves an event from OfficeClip. |
| [List Event Lists](actions/list-event-lists.md) | read | Retrieves event lists from OfficeClip. |
| [List Events](actions/list-events.md) | read | Retrieves events from OfficeClip. |
| [Update Event Detail](actions/update-event-detail.md) | update | Updates an event in OfficeClip. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates an expense in OfficeClip. |
| [Create Expense Detail](actions/create-expense-detail.md) | create | Creates an expense detail in OfficeClip. |
| [Delete Expense](actions/delete-expense.md) | delete | Deletes an expense from OfficeClip. |
| [Delete Expense Detail](actions/delete-expense-detail.md) | delete | Deletes an expense detail from OfficeClip. |
| [Get Expense](actions/get-expense.md) | read | Retrieves an expense from OfficeClip. |
| [Get Expense Detail](actions/get-expense-detail.md) | read | Retrieves an expense detail from OfficeClip. |
| [List Expense Details](actions/list-expense-details.md) | read | Retrieves expense details from OfficeClip. |
| [List Expense Group Profiles](actions/list-expense-group-profiles.md) | read | Retrieves expense group profiles from OfficeClip. |
| [List Expense Lists](actions/list-expense-lists.md) | read | Retrieves expense lists from OfficeClip. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from OfficeClip. |
| [Update Expense](actions/update-expense.md) | update | Updates an expense in OfficeClip. |
| [Update Expense Detail](actions/update-expense-detail.md) | update | Updates an expense detail in OfficeClip. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image Detail](actions/create-image-detail.md) | create | Creates an image detail in OfficeClip. |
| [Get Image Detail](actions/get-image-detail.md) | read | Retrieves image details by image URL from OfficeClip. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a note in OfficeClip. |
| [Create Note Detail](actions/create-note-detail.md) | create | Creates a note detail in OfficeClip. |
| [Delete Note](actions/delete-note.md) | delete | Deletes a note from OfficeClip. |
| [Delete Note Detail](actions/delete-note-detail.md) | delete | Deletes a note detail from OfficeClip. |
| [Get Note](actions/get-note.md) | read | Retrieves a note from OfficeClip. |
| [Get Note Detail](actions/get-note-detail.md) | read | Retrieves a note detail from OfficeClip. |
| [List Note Details](actions/list-note-details.md) | read | Retrieves note details from OfficeClip. |
| [List Note Summaries](actions/list-note-summaries.md) | read | Retrieves note summaries from OfficeClip. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from OfficeClip. |
| [Update Note](actions/update-note.md) | update | Updates a note in OfficeClip. |
| [Update Note Detail](actions/update-note-detail.md) | update | Updates a note detail in OfficeClip. |

### Notebook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notebook](actions/create-notebook.md) | create | Creates a notebook in OfficeClip. |
| [Delete Notebook](actions/delete-notebook.md) | delete | Deletes a notebook from OfficeClip. |
| [List Notebooks](actions/list-notebooks.md) | read | Retrieves notebooks from OfficeClip. |
| [Update Notebook](actions/update-notebook.md) | update | Updates a notebook in OfficeClip. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile Lists](actions/get-profile-lists.md) | read | Retrieves profile lists from OfficeClip. |

### Regarding

| Action | Operation | Description |
| --- | --- | --- |
| [List Regarding](actions/list-regarding.md) | read | Retrieves regarding lists from OfficeClip. |

### Sub Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sub Task](actions/create-sub-task.md) | create | Creates a subtask in OfficeClip. |
| [Delete Sub Task](actions/delete-sub-task.md) | delete | Deletes a subtask from OfficeClip. |
| [Update Sub Task](actions/update-sub-task.md) | update | Updates a subtask in OfficeClip. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Detail](actions/create-task-detail.md) | create | Creates a task detail in OfficeClip. |
| [Delete Task Detail](actions/delete-task-detail.md) | delete | Deletes a task detail from OfficeClip. |
| [Get Task Detail](actions/get-task-detail.md) | read | Retrieves a task detail from OfficeClip. |
| [Get Task Detail by Query ID](actions/get-task-detail-by-query-id.md) | read | Retrieves task details by query ID from OfficeClip. |
| [List Task Lists](actions/list-task-lists.md) | read | Retrieves task lists from OfficeClip. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from OfficeClip. |
| [Update Task Detail](actions/update-task-detail.md) | update | Updates a task detail in OfficeClip. |
| [Update Task Status](actions/update-task-status.md) | update | Updates a task's completion status in OfficeClip. |

### Te Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List TE Comments](actions/list-te-comments.md) | read | Retrieves timesheet and expense comments from OfficeClip. |

### Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Off Detail](actions/create-time-off-detail.md) | create | Creates a time off entry in OfficeClip. |
| [Delete Time Off Detail](actions/delete-time-off-detail.md) | delete | Deletes a time off entry from OfficeClip. |
| [Get Time Off Detail](actions/get-time-off-detail.md) | read | Retrieves a time off entry from OfficeClip. |
| [List Time Off Group Profiles](actions/list-time-off-group-profiles.md) | read | Retrieves time off group profiles from OfficeClip. |
| [List Time Off Lists](actions/list-time-off-lists.md) | read | Retrieves time off lists from OfficeClip. |
| [List Time Offs](actions/list-time-offs.md) | read | Retrieves time off entries from OfficeClip. |
| [Update Time Off Detail](actions/update-time-off-detail.md) | update | Updates a time off entry in OfficeClip. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Timesheet](actions/create-timesheet.md) | create | Creates a timesheet in OfficeClip. |
| [Create Timesheet Detail](actions/create-timesheet-detail.md) | create | Creates a timesheet detail in OfficeClip. |
| [Delete Timesheet](actions/delete-timesheet.md) | delete | Deletes a timesheet from OfficeClip. |
| [Delete Timesheet Detail](actions/delete-timesheet-detail.md) | delete | Deletes a timesheet detail from OfficeClip. |
| [Get Timesheet](actions/get-timesheet.md) | read | Retrieves a timesheet from OfficeClip. |
| [Get Timesheet Detail](actions/get-timesheet-detail.md) | read | Retrieves a timesheet detail from OfficeClip. |
| [List Timesheet Details](actions/list-timesheet-details.md) | read | Retrieves timesheet details from OfficeClip. |
| [List Timesheet Group Profiles](actions/list-timesheet-group-profiles.md) | read | Retrieves timesheet group profiles from OfficeClip. |
| [List Timesheet Lists](actions/list-timesheet-lists.md) | read | Retrieves timesheet lists from OfficeClip. |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves timesheets from OfficeClip. |
| [Update Timesheet](actions/update-timesheet.md) | update | Updates a timesheet in OfficeClip. |
| [Update Timesheet Detail](actions/update-timesheet-detail.md) | update | Updates a timesheet detail in OfficeClip. |

### Tracker

| Action | Operation | Description |
| --- | --- | --- |
| [List Tracker Lists](actions/list-tracker-lists.md) | read | Retrieves tracker lists from OfficeClip. |

### Tracker Binder

| Action | Operation | Description |
| --- | --- | --- |
| [List Tracker Binders](actions/list-tracker-binders.md) | read | Retrieves tracker binders from OfficeClip. |

### Tracker Case

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tracker Case Detail](actions/create-tracker-case-detail.md) | create | Creates a tracker case detail in OfficeClip. |
| [Delete Tracker Case Detail](actions/delete-tracker-case-detail.md) | delete | Deletes a tracker case detail from OfficeClip. |
| [Get Tracker Case Detail](actions/get-tracker-case-detail.md) | read | Retrieves a tracker case detail from OfficeClip. |
| [List Tracker Cases](actions/list-tracker-cases.md) | read | Retrieves tracker cases from OfficeClip. |
| [Update Tracker Case Detail](actions/update-tracker-case-detail.md) | update | Updates a tracker case detail in OfficeClip. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from OfficeClip. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow Summary](actions/create-workflow-summary.md) | create | Creates a workflow summary in OfficeClip. |
| [List Workflow Summaries](actions/list-workflow-summaries.md) | read | Retrieves workflow summaries from OfficeClip. |

