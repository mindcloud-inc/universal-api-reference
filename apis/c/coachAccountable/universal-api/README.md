# <img src="https://images.mindcloud.co/apps/icons/coach-accountable_1774032154246.png" alt="CoachAccountable logo" width="28" height="28"> CoachAccountable: Universal API

CoachAccountable API wrapper for client, action, metric, appointment, session, agreement, invoice, engagement, course, and group workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coachAccountable/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 99
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.coachaccountable.com
- **Vendor API docs:** https://www.coachaccountable.com/APIDocs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Profile](actions/get-account-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/get-account-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (99)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Profile](actions/get-account-profile.md) | read | Retrieves an account profile from CoachAccountable. |

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Action](actions/cancel-action.md) | update | Cancels an action in CoachAccountable. |
| [Create Action](actions/create-action.md) | create | Creates an action in CoachAccountable. |
| [Delete Action](actions/delete-action.md) | delete | Deletes an action from CoachAccountable. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from CoachAccountable. |
| [Mark Action Done](actions/mark-action-done.md) | update | Marks an action done in CoachAccountable. |
| [Uncancel Action](actions/uncancel-action.md) | update | Uncancels an action in CoachAccountable. |
| [Unmark Action Done](actions/unmark-action-done.md) | update | Unmarks an action done in CoachAccountable. |
| [Update Action](actions/update-action.md) | update | Updates an action in CoachAccountable. |

### Action Project

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Action Project](actions/delete-action-project.md) | delete | Deletes an action project from CoachAccountable. |
| [List Action Projects](actions/list-action-projects.md) | read | Retrieves action projects from CoachAccountable. |

### Action Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Action Reminders](actions/clear-action-reminders.md) | update | Clears action reminders in CoachAccountable. |
| [Delete Action Reminder](actions/delete-action-reminder.md) | delete | Deletes an action reminder from CoachAccountable. |
| [List Action Reminders](actions/list-action-reminders.md) | read | Retrieves action reminders from CoachAccountable. |
| [Set Action Reminders](actions/set-action-reminders.md) | update | Updates action reminders in CoachAccountable. |

### Agreement

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Agreement](actions/delete-agreement.md) | delete | Deletes an agreement from CoachAccountable. |
| [Issue Agreement](actions/issue-agreement.md) | create | Issues an agreement in CoachAccountable. |
| [List Agreements](actions/list-agreements.md) | read | Retrieves agreements from CoachAccountable. |

### Agreement Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Agreement Templates](actions/list-agreement-templates.md) | read | Retrieves agreement templates from CoachAccountable. |

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Appointment](actions/cancel-appointment.md) | update | Cancels an appointment in CoachAccountable. |
| [Create Appointment](actions/create-appointment.md) | create | Creates an appointment in CoachAccountable. |
| [Delete Appointment](actions/delete-appointment.md) | delete | Deletes an appointment from CoachAccountable. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves appointments from CoachAccountable. |

### Appointment Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Appointment Settings](actions/get-client-appointment-settings.md) | read | Retrieves client appointment settings from CoachAccountable. |
| [Set Client Appointment Settings](actions/set-client-appointment-settings.md) | update | Updates client appointment settings in CoachAccountable. |

### Appointment Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Appointment Types](actions/list-appointment-types.md) | read | Retrieves appointment types from CoachAccountable. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Client](actions/activate-client.md) | update | Activates a client in CoachAccountable. |
| [Create Client](actions/create-client.md) | create | Creates a client in CoachAccountable. |
| [Deactivate Client](actions/deactivate-client.md) | update | Deactivates a client in CoachAccountable. |
| [Delete Client](actions/delete-client.md) | delete | Deletes a client from CoachAccountable. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from CoachAccountable. |
| [Invite Client](actions/invite-client.md) | create | Sends a client invite in CoachAccountable. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from CoachAccountable. |
| [Update Client](actions/update-client.md) | update | Updates a client in CoachAccountable. |

### Client Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Data By Field](actions/get-client-data-by-field.md) | read | Retrieves client data by field from CoachAccountable. |

### Client Data Activity Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Data Activity Stats](actions/get-client-data-activity-stats.md) | read | Retrieves client activity stats from CoachAccountable. |

### Client File

| Action | Operation | Description |
| --- | --- | --- |
| [Add Client File From URL](actions/add-client-file-from-url.md) | create | Adds a client file from a URL in CoachAccountable. |
| [Upload Client File](actions/upload-client-file.md) | create | Uploads a client file to CoachAccountable. |

### Client Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Set Client Profile Extra](actions/set-client-profile-extra.md) | update | Updates client profile extras in CoachAccountable. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from CoachAccountable. |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [List Courses](actions/list-courses.md) | read | Retrieves courses from CoachAccountable. |

### Course Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Add Course Client Availability](actions/add-course-client-availability.md) | create | Adds course client availability in CoachAccountable. |
| [List Course Availabilities](actions/list-course-availabilities.md) | read | Retrieves course availabilities from CoachAccountable. |
| [List Course Client Availabilities](actions/list-course-client-availabilities.md) | read | Retrieves course client availabilities from CoachAccountable. |
| [Remove Course Client Availability](actions/remove-course-client-availability.md) | delete | Removes course client availability from CoachAccountable. |

### Course Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Enroll Client in Course](actions/enroll-client-in-course.md) | create | Enrolls a client in a CoachAccountable course. |

### Course Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Fast Forward Course Participant](actions/fast-forward-course-participant.md) | update | Fast-forwards a course participant in CoachAccountable. |
| [List Course Client Participants](actions/list-course-client-participants.md) | read | Retrieves course client participants from CoachAccountable. |
| [List Course Group Participants](actions/list-course-group-participants.md) | read | Retrieves course group participants from CoachAccountable. |
| [Pause Course Participant](actions/pause-course-participant.md) | update | Pauses a course participant in CoachAccountable. |
| [Rewind Course Participant](actions/rewind-course-participant.md) | update | Rewinds a course participant in CoachAccountable. |
| [Stop Course Participant](actions/stop-course-participant.md) | update | Stops a course participant in CoachAccountable. |
| [Unpause Course Participant](actions/unpause-course-participant.md) | update | Unpauses a course participant in CoachAccountable. |

### Engagement

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Engagement](actions/cancel-engagement.md) | update | Cancels an engagement in CoachAccountable. |
| [Complete Engagement](actions/complete-engagement.md) | update | Completes an engagement in CoachAccountable. |
| [Create Engagement for Client](actions/create-engagement-for-client.md) | create | Creates a client engagement in CoachAccountable. |
| [Delete Engagement](actions/delete-engagement.md) | delete | Deletes an engagement from CoachAccountable. |
| [List Engagements](actions/list-engagements.md) | read | Retrieves engagements from CoachAccountable. |
| [Reopen Engagement](actions/reopen-engagement.md) | update | Reopens an engagement in CoachAccountable. |
| [Update Engagement](actions/update-engagement.md) | update | Updates an engagement in CoachAccountable. |

### Engagement Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Engagement Templates](actions/list-engagement-templates.md) | read | Retrieves engagement templates from CoachAccountable. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from CoachAccountable. |

### Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Group Client Member](actions/activate-group-client-member.md) | update | Activates a group client member in CoachAccountable. |
| [Add Client to Group](actions/add-client-to-group.md) | create | Adds a client to a CoachAccountable group. |
| [Deactivate Group Client Member](actions/deactivate-group-client-member.md) | update | Deactivates a group client member in CoachAccountable. |
| [List Group Client Members](actions/list-group-client-members.md) | read | Retrieves group client members from CoachAccountable. |
| [List Group Coach Members](actions/list-group-coach-members.md) | read | Retrieves group coach members from CoachAccountable. |
| [Remove Group Client Member](actions/remove-group-client-member.md) | delete | Removes a group client member from CoachAccountable. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates an invoice in CoachAccountable. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an invoice from CoachAccountable. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from CoachAccountable. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from CoachAccountable. |
| [Send Invoice](actions/send-invoice.md) | update | Sends an invoice from CoachAccountable. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an invoice in CoachAccountable. |

### Invoice Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Invoice Payment](actions/delete-invoice-payment.md) | delete | Deletes an invoice payment from CoachAccountable. |
| [List Invoice Payments](actions/list-invoice-payments.md) | read | Retrieves invoice payments from CoachAccountable. |
| [Record Invoice Payment](actions/record-invoice-payment.md) | create | Records an invoice payment in CoachAccountable. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Create Metric](actions/create-metric.md) | create | Creates a metric in CoachAccountable. |
| [Delete Metric](actions/delete-metric.md) | delete | Deletes a metric from CoachAccountable. |
| [List Metrics](actions/list-metrics.md) | read | Retrieves metrics from CoachAccountable. |
| [Mark Metric Complete](actions/mark-metric-complete.md) | update | Marks a metric complete in CoachAccountable. |
| [Unmark Metric Complete](actions/unmark-metric-complete.md) | update | Unmarks a metric complete in CoachAccountable. |
| [Update Metric](actions/update-metric.md) | update | Updates a metric in CoachAccountable. |

### Metric Data

| Action | Operation | Description |
| --- | --- | --- |
| [Add Metric Data](actions/add-metric-data.md) | create | Adds metric data in CoachAccountable. |
| [Clear Metric Day Data](actions/clear-metric-day-data.md) | update | Clears metric day data in CoachAccountable. |

### Offering

| Action | Operation | Description |
| --- | --- | --- |
| [List Offerings](actions/list-offerings.md) | read | Retrieves offerings from CoachAccountable. |

### Offering Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Offering Collections](actions/list-offering-collections.md) | read | Retrieves offering collections from CoachAccountable. |

### Offering Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Offering Submissions](actions/list-offering-submissions.md) | read | Retrieves offering submissions from CoachAccountable. |

### Personnel

| Action | Operation | Description |
| --- | --- | --- |
| [List Personnel](actions/list-personnel.md) | read | Retrieves personnel from CoachAccountable. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a session in CoachAccountable. |
| [Delete Session](actions/delete-session.md) | delete | Deletes a session from CoachAccountable. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions from CoachAccountable. |
| [Update Session](actions/update-session.md) | update | Updates a session in CoachAccountable. |

### Worksheet

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Worksheet](actions/delete-worksheet.md) | delete | Deletes a worksheet from CoachAccountable. |
| [List Worksheets](actions/list-worksheets.md) | read | Retrieves worksheets from CoachAccountable. |

### Worksheet Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Worksheet Reminders](actions/clear-worksheet-reminders.md) | update | Clears worksheet reminders in CoachAccountable. |
| [Delete Worksheet Reminder](actions/delete-worksheet-reminder.md) | delete | Deletes a worksheet reminder from CoachAccountable. |
| [List Worksheet Reminders](actions/list-worksheet-reminders.md) | read | Retrieves worksheet reminders from CoachAccountable. |
| [Set Worksheet Reminders](actions/set-worksheet-reminders.md) | update | Updates worksheet reminders in CoachAccountable. |

